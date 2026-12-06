---
date: 2026-12-10
slug: database-covering-index
title: 커버링 인덱스
---

## 질문
orders 테이블에 (user_id, created_at) 인덱스가 있습니다. 같은 조건으로 조회할 때 SELECT *로 모든 컬럼을 가져오는 쿼리와, user_id와 created_at만 가져오는 쿼리 중 어느 쪽이 더 적은 작업으로 끝날 가능성이 높을까요?

## 정답
user_id와 created_at만 가져오는 쿼리가 더 유리합니다. 이 쿼리가 필요로 하는 컬럼은 모두 인덱스에 들어 있어서, 데이터베이스가 테이블 본문을 읽지 않고 인덱스만으로 결과를 만들 수 있습니다. 이렇게 쿼리에 필요한 컬럼을 모두 담고 있는 인덱스를 **커버링 인덱스**라고 합니다.

SELECT *로 모든 컬럼을 가져오는 쿼리는 인덱스로 위치를 찾은 다음, 행마다 테이블에 가서 나머지 컬럼을 가져와야 합니다.

## 해설
### 두 쿼리 비교

```sql
-- ① 모든 컬럼
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC;
-- ② 인덱스 컬럼만
SELECT user_id, created_at FROM orders WHERE user_id = 42 ORDER BY created_at DESC;
```

### 인덱스를 찾은 다음의 일

일반적인 인덱스에는 인덱스 컬럼 값과 실제 행의 위치(또는 기본 키)만 들어 있습니다. `SELECT *`처럼 인덱스에 없는 컬럼이 필요하면, 찾은 행마다 테이블을 한 번씩 더 읽어야 합니다. 결과 행이 많고 행들이 디스크 곳곳에 흩어져 있을수록 이 추가 읽기 비용이 커집니다.

![왼쪽은 사서가 색인 카드를 본 뒤 서가까지 여러 번 오가며 책을 꺼내고, 오른쪽은 필요한 정보가 이미 색인 카드에 적혀 있어 카드만 보고 끝내는 비교 그림](../images/database-covering-index.png)

색인 카드는 인덱스, 서가의 책은 테이블 본문에 대응하는 비유입니다. 필요한 정보가 카드에 모두 있으면 서가까지 갈 필요가 없습니다.

### 실행 계획에서 확인하기

- MySQL은 `EXPLAIN` 결과의 `Extra`에 `Using index`가 보이면 인덱스만 읽었다는 뜻입니다.
- PostgreSQL은 `Index Only Scan`으로 표시됩니다. 다만 최근에 바뀐 페이지는 가시성 확인을 위해 테이블을 읽을 수 있어서, `VACUUM`이 잘 되어 있을수록 효과가 큽니다.

### 컬럼을 인덱스에 더 넣으면?

```sql
-- PostgreSQL: 검색 키는 아니지만 결과용 컬럼을 함께 저장
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at) INCLUDE (status);
```

자주 쓰는 조회라면 필요한 컬럼을 인덱스에 추가해 커버링 인덱스로 만들 수 있습니다. 하지만 인덱스가 커지면 저장 공간이 늘고, `INSERT`·`UPDATE` 때마다 인덱스도 함께 고쳐야 해서 쓰기가 느려집니다.

### 기억할 점

- 습관적인 `SELECT *` 대신 필요한 컬럼만 조회하면 커버링 인덱스를 활용할 기회가 생깁니다.
- 모든 쿼리를 커버하려고 인덱스를 늘리기보다, 자주 실행되고 느린 쿼리부터 실행 계획을 보고 판단합니다.

### 참고 자료

- [PostgreSQL Documentation — Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [MySQL Reference Manual — EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html)
