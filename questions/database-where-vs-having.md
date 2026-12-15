---
date: 2026-12-18
slug: database-where-vs-having
title: WHERE와 HAVING의 차이
---

## 질문
주문 테이블에서 "총 주문 금액이 10만 원 이상인 고객"을 찾으려고 WHERE SUM(amount) >= 100000을 썼더니 오류가 났습니다. 왜 그럴까요? WHERE와 HAVING은 어떻게 다른가요?

## 퀴즈
1. SUM() 함수는 숫자 컬럼에 직접 쓸 수 없고 서브쿼리에서만 가능해서
2. WHERE는 정렬 이후에 실행돼서 집계 결과를 덮어쓰기 때문에
3. WHERE는 GROUP BY 전에 개별 행을 거르고, HAVING은 그룹을 묶은 뒤 집계 결과를 거르기 때문에
정답: 3

## 정답
`WHERE`는 그룹을 만들기 **전에** 개별 행을 거르는 조건이라, 아직 계산되지 않은 `SUM()` 같은 집계 결과를 쓸 수 없습니다. 집계 결과로 거르려면 `GROUP BY`로 그룹을 만든 **후에** 적용되는 `HAVING`을 써야 합니다.

```sql
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING SUM(amount) >= 100000;
```

## 해설
### SQL이 처리되는 순서

SQL은 적힌 순서와 다르게, 논리적으로는 대략 이 순서로 처리됩니다.

1. `FROM`: 테이블에서 행을 가져옵니다.
2. `WHERE`: 개별 행을 거릅니다.
3. `GROUP BY`: 남은 행을 그룹으로 묶습니다.
4. `HAVING`: 그룹을 거릅니다.
5. `SELECT`: 출력할 값을 계산합니다.
6. `ORDER BY`: 정렬합니다.

`WHERE` 단계에는 그룹이 아직 없으므로 그룹의 합계도 없습니다.

![영수증 낱장을 먼저 거르는 WHERE 검사대, 고객별 바구니로 묶는 GROUP BY, 바구니 합계를 보고 거르는 HAVING 검사대가 순서대로 이어진 컨베이어 그림](../images/database-where-vs-having.png)

낱장 영수증을 보는 검사대가 WHERE, 고객별로 묶은 바구니의 합계를 보는 검사대가 HAVING입니다. 합계는 바구니로 묶은 뒤에야 알 수 있습니다.

### 둘을 함께 쓰기

```sql
-- 2026년 결제 완료 주문만으로, 총액 10만 원 이상인 고객
SELECT customer_id, SUM(amount) AS total
FROM orders
WHERE status = 'PAID' AND ordered_at >= '2026-01-01'
GROUP BY customer_id
HAVING SUM(amount) >= 100000;
```

행 하나만 보고 판단할 수 있는 조건(`status`, `ordered_at`)은 `WHERE`에, 그룹 전체를 봐야 아는 조건(합계)은 `HAVING`에 둡니다.

### 행 조건은 WHERE에 두는 것이 좋아요

`HAVING customer_id > 100`처럼 집계와 관계없는 조건도 문법상 쓸 수 있는 경우가 있지만, `WHERE`에 두는 것이 의도가 분명합니다. 그룹을 만들기 전에 행을 줄이면 묶고 계산할 데이터도 줄어듭니다. 옵티마이저가 알아서 옮겨 주기도 하지만 항상 그렇다고 기대하지 않는 것이 좋습니다.

### 기억할 점

- `SELECT`에서 붙인 별칭(`total`)을 `HAVING`에서 쓸 수 있는지는 데이터베이스마다 다릅니다. MySQL은 허용하지만 PostgreSQL은 허용하지 않으므로, 집계식을 그대로 쓰는 것이 안전합니다.
- `WHERE`에서 `SELECT` 별칭을 쓸 수 없는 것도 같은 처리 순서 때문입니다.

### 참고 자료

- [PostgreSQL Documentation — The GROUP BY and HAVING Clauses](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
