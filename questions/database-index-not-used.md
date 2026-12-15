---
date: 2026-12-16
slug: database-index-not-used
title: 인덱스가 있는데도 사용되지 않는 경우
---

## 질문
users 테이블의 email 컬럼에 인덱스가 있는데, 이메일을 소문자로 바꾼 값으로 비교하거나 앞부분을 와일드카드로 시작하는 LIKE 검색을 하니 전체 테이블을 훑는 실행 계획이 나왔습니다. 왜 인덱스를 쓰지 못할까요?

## 퀴즈
1. 인덱스는 문자열 타입 컬럼에는 아예 적용되지 않아서
2. 인덱스는 원래 값 기준으로 정렬돼 있어 가공된 값이나 앞이 비어 있는 패턴은 바로 찾을 수 없어서
3. LIKE 조건이 들어가면 옵티마이저가 항상 전체 스캔을 강제해서
정답: 2

## 정답
인덱스는 **컬럼에 저장된 원래 값**을 정렬해 둔 것입니다. `LOWER(email)`처럼 컬럼을 가공하면, 가공된 값은 인덱스에 정렬되어 있지 않으므로 인덱스로 위치를 찾을 수 없습니다. `LIKE '%@gmail.com'`처럼 앞부분이 정해지지 않은 검색도 어디서부터 찾아야 할지 알 수 없어 인덱스를 활용하기 어렵습니다.

컬럼은 그대로 두고 비교 값을 가공하거나, 가공한 값 자체로 인덱스(함수 기반 인덱스)를 만들어 해결할 수 있습니다.

## 해설
### 인덱스를 못 쓰는 대표적인 쿼리

```sql
-- 컬럼에 함수 적용
SELECT * FROM users WHERE LOWER(email) = 'kim@example.com';

-- 앞이 정해지지 않은 LIKE
SELECT * FROM users WHERE email LIKE '%@example.com';

-- 컬럼에 연산 적용
SELECT * FROM orders WHERE price * 1.1 > 11000;
```

![가나다순 전화번호부에서 김으로 시작하는 이름은 바로 찾지만, 이름 끝 글자로 찾거나 이름을 바꿔 적은 값으로 찾을 때는 처음부터 전부 훑어야 하는 비교 그림](../images/database-index-not-used.png)

전화번호부는 원래 값 기준으로 정렬된 인덱스의 비유입니다. 앞부분으로는 바로 찾아갈 수 있지만, 끝 글자나 가공한 값은 정렬 순서와 맞지 않아 처음부터 훑어야 합니다.

### 고치는 방법

```sql
-- 저장할 때부터 소문자로 정규화했다면 컬럼을 그대로 비교
SELECT * FROM users WHERE email = 'kim@example.com';

-- 가공한 값으로 인덱스 만들기 (PostgreSQL, MySQL 8.0.13+)
CREATE INDEX idx_users_email_lower ON users ((LOWER(email)));

-- 연산은 반대쪽 값으로 옮기기
SELECT * FROM orders WHERE price > 11000 / 1.1;
```

`LIKE 'kim%'`처럼 앞부분이 정해진 검색은 범위 검색으로 바꿀 수 있어 인덱스를 쓸 수 있습니다. 다만 PostgreSQL에서 기본 정렬 규칙(collation)이 `C`가 아니면 `text_pattern_ops` 같은 별도 연산자 클래스가 필요할 수 있습니다.

### 타입이 다를 때도 조심해요

문자열 컬럼 `phone`을 `WHERE phone = 01012345678`처럼 숫자와 비교하면, MySQL은 컬럼 값을 숫자로 바꿔 비교하므로 인덱스를 쓰지 못합니다. 비교 값의 타입을 컬럼 타입에 맞추세요.

### 기억할 점

- 인덱스가 있어도 쓸지 말지는 옵티마이저가 결정합니다. 조건에 맞는 행이 너무 많으면 일부러 전체 스캔을 고르기도 합니다.
- 추측하지 말고 `EXPLAIN`으로 실제 실행 계획을 확인합니다.

### 참고 자료

- [PostgreSQL Documentation — Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
- [MySQL Reference Manual — Functional Key Parts](https://dev.mysql.com/doc/refman/8.0/en/create-index.html#create-index-functional-key-parts)
