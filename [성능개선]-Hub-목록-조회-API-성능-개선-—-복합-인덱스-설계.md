## 배경

Hub 목록 조회 API에서 심각한 성능 이슈가 발견되었습니다.  
K6 부하 테스트 결과 759개의 요청 중 727개가 실패하고 p95 응답시간이 **59.15s** 에 달하는것을 확인하였습니다.

## 기존 구조

### 쿼리

```java
@Query("""
    select h
    from HubEntity h
    where h.owner.id = :userId
       or exists (
           select 1
           from HubPermissionEntity hp
           where hp.user.id = :userId
             and hp.hub = h
       )
""")
Page<HubEntity> findByUserId(
        @Param("userId") Long userId,
        Pageable pageable
);
```

### 테이블 구조

```sql
CREATE TABLE hubs (
    id       bigint NOT NULL AUTO_INCREMENT,
    user_id  bigint DEFAULT NULL,  -- owner
    ...
    PRIMARY KEY (id),
    KEY FK_user (user_id)          -- FK 기본 인덱스
);

CREATE TABLE hub_permissions (
    id      bigint NOT NULL AUTO_INCREMENT,
    hub_id  bigint DEFAULT NULL,
    user_id bigint DEFAULT NULL,
    action  enum('CREATE','DELETE','READ','UPDATE'),
    PRIMARY KEY (id),
    KEY idx_hub  (hub_id),         -- FK 기본 인덱스
    KEY idx_user (user_id)         -- FK 기본 인덱스
);
```
### K6 부하 테스트 결과 (50 RPS, 2분, 총 6000 요청)
<img width="863" height="873" alt="스크린샷 2026-04-18 125843" src="https://github.com/user-attachments/assets/5b043a3e-2594-4ef8-99e2-ba978ba0b479" />


### EXPLAIN ANALYZE 결과 (기존)

```
-> Filter: ((h.user_id = 15) or exists(select #2))
     (cost=1005 rows=9991) (actual time=1.56..4684 rows=10000 loops=1)
    -> Table scan on h
         (cost=1005 rows=9991) (actual time=0.0381..6.42 rows=10000 loops=1)
    -> Select #2 (subquery in condition; dependent)
        -> Limit: 1 row(s)
             (cost=678 rows=1) (actual time=0.467..0.467 rows=1 loops=9975)
            -> Filter: (hp.user_id = 15)
                 (cost=678 rows=2.93) (actual time=0.467..0.467 rows=1 loops=9975)
                -> Index lookup on hp using idx_hub (hub_id=h.id)
                     (cost=678 rows=684) (actual time=0.463..0.465 rows=55.6 loops=9975)
```

### 문제 원인

**① hubs 풀스캔**

```
Table scan on h  (rows=10000)  actual time=6.42ms
```

`hubs` 테이블 10000행을 전부 읽었으며

**② EXISTS 서브쿼리 9975번 반복**

```
loops=9975
```

EXISTS는 **상관 서브쿼리(Correlated Subquery)** 이기 때문에.  
바깥 쿼리의 **행마다** 서브쿼리를 반복 실행합니다.

**③ idx_hub(hub_id) 단독 인덱스의 한계**

```
Index lookup on hp using idx_hub (hub_id=h.id)  rows=684
Filter: (hp.user_id = 15)                        → 다시 필터링
```

`hub_id`로 찾으면 평균 **684행**이 나옵니다.  
이 중에서 `user_id=15`를 다시 필터링하기 때문에 불필요한 행을 대량으로 또 읽습니다.

```
0.467ms × 9975번 = 총 4,658ms (actual time=4684ms)
```

### 시간복잡도

```
hubs 풀스캔:          O(N)
행마다 EXISTS 실행:   O(N × M)    N=10000(hubs), M=684(hub_id당 평균 rows)
총합:                 O(N × M)    ← 사실상 풀스캔 수준
```

---

## 해결 — 복합 인덱스 설계

### 추가한 인덱스

```sql
--  hub_permissions 복합 인덱스
CREATE INDEX idx_hub_permissions_user_hub
    ON hub_permissions(user_id, hub_id);
```

### 복합 인덱스 설계 이유

**선두 컬럼을 user_id로 선택한 이유**

```
기존 idx_hub (hub_id):
  hub_id조회로 평균 684행 얻은 뒤 user_id로 다시 필터링하여
  불필요한 행을 대량으로 읽고있었습니다.

복합 인덱스 (user_id, hub_id):
  user_id로 먼저 범위를 좁힌 뒤 hub_id를 통해 최종 확정하여
  읽는 행 수가 극적으로 감소하였습니다.
```

B-Tree 인덱스는 **선두 컬럼 기준으로 정렬**되기 때문에  
카디널리티가 높고 WHERE 조건에서 범위를 가장 많이 좁혀주는 `user_id`를 선두로 선택하였습니다.

**Covering Index 효과**

```
EXISTS 서브쿼리 조건:
  WHERE hp.user_id = :userId AND hp.hub_id = h.id

복합 인덱스 (user_id, hub_id) 가 두 컬럼을 모두 커버
→ 테이블 접근 없이 인덱스만으로 조건 해결 (Index Only Scan)
```

### EXPLAIN ANALYZE 결과 (복합 인덱스 적용 후)

```
-> Filter: ((h.user_id = 15) or exists(select #2))
     (cost=1005 rows=9991) (actual time=0.0432..14 rows=10000 loops=1)
    -> Table scan on h
         (cost=1005 rows=9991) (actual time=0.0307..1.97 rows=10000 loops=1)
    -> Select #2 (subquery in condition; dependent)
        -> Limit: 1 row(s)
             (cost=1.39 rows=1) (actual time=976e-6..992e-6 rows=1 loops=9975)
            -> Covering index lookup on hp using idx_user_hub (user_id=15, hub_id=h.id)
                 (cost=1.39 rows=3.82) (actual time=909e-6..909e-6 rows=1 loops=9975)
```

### 변화 비교

| 항목 | 기존 | 복합 인덱스 적용 후 |
|------|------|------------------|
| 인덱스 | idx_hub (hub_id) | idx_user_hub (user_id, hub_id) |
| 서브쿼리 1회 비용 | 0.467ms (rows=684) | 0.000976ms (rows=3.82) |
| 서브쿼리 총 비용 | **4,658ms** | **9.7ms** |
| actual time | 4684ms | 14ms |

```
서브쿼리 1회당 읽는 행: 684 → 3.82  (약 179배 감소)
서브쿼리 총 실행 시간: 4658ms → 9.7ms
```

### 시간복잡도 변화

```
기존:  O(N × M)       N=10000, M=684  → 사실상 풀스캔 수준
개선:  O(N × logM)    Covering Index로 M이 3.82로 감소
```

### K6 부하 테스트 결과 (50 RPS, 2분, 총 6000 요청)
<img width="910" height="768" alt="스크린샷 2026-04-18 150925" src="https://github.com/user-attachments/assets/7b860dc6-49a5-45e7-9295-b7df1264b90a" />

| 단계 | 인덱스 | p95 응답시간 | 성공률 |
|------|--------|-------------|--------|
| 기존 | FK 기본 인덱스 (hub_id) | 59.15s | 4.3% (32/759) |
| 개선 | 복합 인덱스 (user_id, hub_id) | **34.51ms** | **100%** |

### p95 응답시간: 59.15s -> 34.51ms (99.9% 개선)

---

## 결론
- **성과**
   - 평균 응답 시간 48.82s -> 30.37밀리초(0.03037초)로 개선
   - p95 기준 59.15s -> 34.51ms로 개선(약 99.9%개선)
   - 성공률 4.3% -> 100%로 개선

## 배운점

Hub 목록 조회 API 성능 개선 과정에서 가장 중요한 학습은 인덱스 설계와 실행 계획 분석이었습니다.<br>
초기에는 InnoDB가 FK 컬럼에 자동 생성하는 단일 인덱스만 존재하였고 이로 인해 EXISTS 서브쿼리가 실행될 때마다 평균 684개의 불필요한 행을 읽으며 9,975번 반복 실행되어 총 4,658ms의 시간이 소요되고 있었습니다. EXPLAIN ANALYZE를 통해 병목 구간을 특정한 뒤 카디널리티가 높은 user_id를 선두 컬럼으로 하는 복합 인덱스(user_id, hub_id)를 설계했습니다.<br>
그 결과 Covering Index 효과까지 얻어 서브쿼리 1회당 읽는 행이 684개에서 3.82개로 줄었으며 K6 부하 테스트 기준 p95 응답시간을 59.15s에서 34.51ms로 개선할 수 있었습니다.<br>
이 과정에서 실제 쿼리 패턴에 맞는 인덱스를 설계해야 한다는 것과 EXPLAIN ANALYZE로 실제 쿼리를 분석하는 습관이 성능 최적화의 출발점임을 깨달았습니다.

참고자료
[https://kim-hyunjin.tistory.com/15](https://kim-hyunjin.tistory.com/15)