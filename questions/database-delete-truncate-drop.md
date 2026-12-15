---
date: 2026-12-24
slug: database-delete-truncate-drop
title: DELETE, TRUNCATE, DROP의 차이
---

## 질문
테이블의 데이터를 지우는 방법으로 DELETE, TRUNCATE, DROP이 있습니다. 세 명령은 무엇을 지우며, 속도와 되돌릴 수 있는지는 어떻게 다른가요?

## 퀴즈
1. DELETE와 TRUNCATE는 둘 다 테이블 자체를 없애지만, DROP은 행만 지운다
2. DELETE는 WHERE로 일부 행을 지울 수 있고, TRUNCATE는 구조는 남긴 채 모든 행을 빠르게 비우며, DROP은 테이블 자체를 없앤다
3. TRUNCATE는 모든 데이터베이스에서 실행 즉시 커밋되어 절대로 ROLLBACK할 수 없다
정답: 2

## 정답
- **DELETE**는 조건에 맞는 **행**을 하나씩 지웁니다. `WHERE`로 일부만 지울 수 있고, 트랜잭션 안에서 `ROLLBACK`할 수 있습니다. 행마다 기록을 남기므로 많은 행을 지울 때는 느립니다.
- **TRUNCATE**는 테이블의 **모든 행**을 한 번에 비웁니다. 테이블 구조는 남고, 행 단위로 처리하지 않아 훨씬 빠릅니다.
- **DROP**은 **테이블 자체**를 없앱니다. 데이터뿐 아니라 구조, 인덱스, 권한까지 사라집니다.

TRUNCATE와 DROP을 되돌릴 수 있는지는 데이터베이스마다 다릅니다. PostgreSQL은 트랜잭션 안에서 실행하면 `ROLLBACK`할 수 있지만, MySQL은 실행 즉시 암묵적으로 커밋되어 되돌릴 수 없습니다.

## 해설
### 명령 비교

```sql
-- 2025년 이전 로그만 삭제, 테이블은 그대로
DELETE FROM logs WHERE created_at < '2025-01-01';

-- 모든 행 삭제, 테이블 구조는 그대로
TRUNCATE TABLE logs;

-- 테이블 자체를 삭제
DROP TABLE logs;
```

![책장에서 책을 골라 한 권씩 빼는 DELETE, 책장은 두고 책을 한 번에 비우는 TRUNCATE, 책장 자체를 치우는 DROP을 나란히 보여 주는 그림](../images/database-delete-truncate-drop.png)

책장은 테이블 구조, 책은 행입니다. DELETE는 골라서 빼고, TRUNCATE는 한꺼번에 비우고, DROP은 책장까지 없앱니다.

### TRUNCATE가 빠른 이유

DELETE는 행마다 삭제 표시와 로그를 남기고, 행 단위 트리거도 실행합니다. TRUNCATE는 테이블이 쓰던 저장 공간을 통째로 비우거나 새로 할당하는 방식이라 행 수와 거의 관계없이 빠릅니다. 대신 `WHERE` 조건을 쓸 수 없고, `ON DELETE` 트리거도 실행되지 않습니다.

### 그 밖의 차이

- **자동 증가 값**: TRUNCATE는 보통 `AUTO_INCREMENT`를 처음 값으로 되돌립니다(PostgreSQL은 `RESTART IDENTITY`를 붙였을 때). DELETE로 모든 행을 지워도 다음 번호는 이어집니다.
- **외래 키**: 다른 테이블이 참조하는 테이블은 TRUNCATE가 거부될 수 있습니다. PostgreSQL은 `CASCADE`로 참조하는 테이블까지 함께 비울 수 있지만 범위를 꼭 확인해야 합니다.
- **락**: TRUNCATE와 DROP은 테이블 전체에 강한 락을 잡아, 실행 중에는 다른 조회도 막힐 수 있습니다.

### 기억할 점

- 운영 DB에서 DELETE를 실행하기 전에는 같은 조건으로 `SELECT COUNT(*)`를 먼저 실행해 지워질 행 수를 확인합니다.
- 되돌릴 수 없는 명령 전에는 백업이 있는지부터 확인하세요.

### 참고 자료

- [PostgreSQL Documentation — TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
- [MySQL Reference Manual — TRUNCATE TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/truncate-table.html)
