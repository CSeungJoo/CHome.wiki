## 📌 배경  
홈서버 환경에서 API 서버와 DB를 함께 운영해야 했으며, 제한된 CPU/메모리 자원에서 안정적인 서비스 운영이 필요했습니다.



## ❗ 문제  
- DB 리소스 사용량이 전체 서비스 성능에 직접 영향  
- 복잡한 분석 쿼리는 없고 대부분 CRUD  
- MySQL vs PostgreSQL 선택 필요  



## 🔍 핵심 비교 (객관적 근거 기반)

### 1. 메모리 사용 구조

- PostgreSQL  
  - 연결마다 별도 프로세스 + 메모리 할당  
  - connection당 추가 메모리 사용 발생  
  - 기본적으로 shared buffer 등으로 **RAM 사용량 큼**  (출처: stitch)

- MySQL  
  - 멀티 스레드 기반 → 메모리 사용 효율적  (출처: stitch)
  - 동일 조건에서 **메모리 압박이 상대적으로 적음**

👉 결론:  
리소스 **제한 환경에서는 MySQL이 더 유리**



### 2. 단순 조회 성능 (CRUD 중심 서비스 핵심)

- MySQL: 약 17% 더 빠른 단순 조회 성능 (출처: CubePath)
- PostgreSQL: 유사하거나 약간 느림

👉 결론:  
일반적인 웹 서비스 **CRUD에서는 MySQL 우위**



### 3. 복잡 쿼리 / 분석 성능

- PostgreSQL:
  - JOIN + 집계 쿼리에서 **2배 이상 빠른 사례** (출처: SQLCheat)
  - 일부 연구에서는 **최대 9~13배 빠른 결과** (출처: MDPI)

👉 결론:  
분석/통계/복잡 쿼리에서는 **PostgreSQL 우위**



### 4. 동시성 및 혼합 워크로드

- PostgreSQL:
  - MVCC 기반 → 읽기/쓰기 동시 처리 강함  
  - 복잡한 트랜잭션 환경에서 안정적 (출처: datacamp)

- MySQL:
  - 단순 트랜잭션에서는 충분  
  - 복잡한 동시성 환경에서는 상대적으로 제한  

👉 결론:  
대규모 트랜잭션/복잡한 시스템 → **PostgreSQL**



### 5. 리소스 사용량 (정리)

- PostgreSQL:
  - shared buffer: RAM의 약 25% 사용
  - connection당 추가 메모리 발생 (출처: index.dev)

- MySQL:
  - 최소 512MB부터 운영 가능
  - 비교적 낮은 메모리 footprint (출처: index.dev)

👉 결론:  
**저사양 환경에서는 체감 차이 발생**



## ⚖️ 최종 판단

본 프로젝트 특성:

- CRUD 중심 서비스  
- 복잡한 분석 쿼리 없음  
- 트래픽 규모 제한적  
- 홈서버 (리소스 제한)



👉 위 조건에서는

- PostgreSQL의 강점 (복잡 쿼리, 확장성) → 활용도 낮음  
- 단점 (메모리, 운영 복잡도) → 실제 리스크  



## ✅ 최종 선택

MySQL 선택

**선택 근거**

1. 메모리 사용량이 낮아 제한된 환경에서 안정적  
2. 단순 조회 성능이 유리  
3. CRUD 중심 서비스에서 충분한 성능  
4. 추가 튜닝 없이도 운영 가능  



## 🤔 트레이드오프 인지

- PostgreSQL 대비:
  - 복잡 쿼리 성능 손해  
  - 확장성 일부 제한  

👉 즉,  
성능을 포기한 것이 아니라 **필요 없는 성능을 배제**한 선택



## 🔄 향후 확장 전략

다음 상황에서 PostgreSQL 전환 고려:

- 분석/통계 쿼리 증가  
- 데이터 규모 증가  
- 복잡한 트랜잭션 요구 증가  



## 핵심 요약

PostgreSQL이 전반적으로 더 강력한 DB이지만,  
제한된 리소스 + CRUD 중심 서비스라는 조건에서는  
MySQL이 더 합리적인 선택이었다.


## 참고 자료
https://www.stitchdata.com/resources/postgresql-vs-mysql

https://cubepath.com/docs/comparison-guide/mysql-vs-postgresql-which-to-choose

https://www.sqlcheat.com/blog/postgresql-vs-mysql-2025-comparison

https://www.mdpi.com/1999-5903/16/10/382

https://www.datacamp.com/blog/postgresql-vs-mysql

https://www.index.dev/skill-vs-skill/database-postgresql-vs-mysql-vs-mongodb-transaction-data