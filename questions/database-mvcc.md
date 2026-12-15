---
date: 2026-12-22
slug: database-mvcc
title: MVCC와 읽기·쓰기의 공존
---

## 질문
한 트랜잭션이 어떤 행을 수정하고 아직 커밋하지 않았을 때, 다른 트랜잭션이 같은 행을 일반 SELECT로 읽으면 기다려야 할까요? PostgreSQL이나 MySQL InnoDB는 이 상황을 어떻게 처리하나요?

## 퀴즈
1. 기다리지 않고, MVCC로 보관된 커밋 완료 이전 버전(스냅샷)을 읽는다
2. 수정 중인 트랜잭션이 커밋될 때까지 일반 SELECT도 행 락을 기다린다
3. 아직 커밋되지 않은 수정 중인 새 값을 바로 읽어 온다
정답: 1

## 정답
기다리지 않습니다. 두 데이터베이스는 **MVCC(다중 버전 동시성 제어)**를 사용해, 행을 수정할 때 이전 버전을 남겨 둡니다. 읽는 트랜잭션은 자신의 스냅샷 기준으로 이미 커밋된 버전을 읽으므로, 수정 중인 트랜잭션의 락을 기다리지 않고 수정 전 값을 봅니다.

그래서 "읽기는 쓰기를 막지 않고, 쓰기는 읽기를 막지 않는다"고 표현합니다. 다만 같은 행을 **동시에 수정**하려는 트랜잭션끼리는 여전히 기다립니다.

## 해설
### 시간 순서로 보기

```sql
-- 트랜잭션 A
BEGIN;
UPDATE products SET price = 12000 WHERE id = 1; -- 원래 10000

-- 트랜잭션 B (A가 커밋하기 전)
SELECT price FROM products WHERE id = 1;  -- 10000, 기다리지 않음

-- 트랜잭션 A
COMMIT;
```

B는 A가 만든 새 버전(12000)이 아직 커밋되지 않았으므로, 그 이전에 커밋된 버전(10000)을 읽습니다.

![한 사람이 가격표를 12000원으로 고쳐 쓰는 동안 옆 사람은 기다리지 않고 이전에 확정된 10000원 사본을 읽는 그림](../images/database-mvcc.png)

고쳐 쓰는 중인 새 버전과 이미 확정된 이전 버전이 함께 남아 있습니다. 읽는 사람은 확정된 버전을 보므로 쓰는 사람을 기다리지 않습니다.

### 이전 버전은 어디에 있을까요?

- **PostgreSQL**은 `UPDATE` 때 테이블 안에 새 행 버전을 추가하고, 옛 버전에는 언제까지 유효한지 표시해 둡니다. 더 이상 아무도 볼 필요가 없는 옛 버전은 `VACUUM`이 정리합니다.
- **MySQL InnoDB**는 행을 그 자리에서 고치고, 이전 값을 undo 로그에 보관합니다. 옛 버전이 필요한 트랜잭션은 undo 로그를 따라가 재구성합니다.

### 스냅샷을 언제 찍느냐

어느 시점의 스냅샷을 볼지는 격리 수준이 정합니다. Read Committed는 문장마다 새 스냅샷을, Repeatable Read는 트랜잭션에서 처음 조회할 때 찍은 스냅샷을 계속 씁니다. 10월 15일의 트랜잭션 격리 수준 질문과 이어지는 내용입니다.

### 기억할 점

- 아주 오래 열려 있는 트랜잭션은 옛 버전 정리를 막아 테이블 비대화(PostgreSQL)나 undo 로그 증가(InnoDB)를 일으킵니다.
- 읽은 값을 바탕으로 수정해야 한다면 일반 `SELECT`가 아니라 `SELECT ... FOR UPDATE` 등으로 락을 잡아야 할 수 있습니다.

### 참고 자료

- [PostgreSQL Documentation — Concurrency Control Introduction](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [MySQL Reference Manual — InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html)
