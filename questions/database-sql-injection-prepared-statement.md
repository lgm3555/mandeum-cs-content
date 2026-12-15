---
date: 2026-12-31
slug: database-sql-injection-prepared-statement
title: SQL 인젝션과 PreparedStatement
---

## 질문
로그인 쿼리를 만들 때 사용자가 입력한 아이디를 문자열 더하기로 SQL에 이어 붙였습니다. 이 방식은 어떤 위험이 있나요? PreparedStatement를 쓰면 왜 안전해지나요?

## 퀴즈
1. PreparedStatement는 입력 문자열에서 따옴표를 자동으로 삭제해서 저장하기 때문에 안전하다
2. PreparedStatement는 테이블 이름과 ORDER BY 컬럼까지 모두 ?로 바인딩해 SQL 구조를 숨겨 준다
3. 문자열 연결은 입력이 SQL 구문으로 해석되는 SQL 인젝션 위험이 있고, PreparedStatement는 SQL 구조를 고정한 채 입력을 값으로만 전달해 막는다
정답: 3

## 정답
입력값이 SQL 문장의 일부로 해석되어, 공격자가 **쿼리의 의미 자체를 바꿀 수 있습니다**. 이를 SQL 인젝션이라고 합니다. 예를 들어 아이디에 `' OR '1'='1' --`를 넣으면 조건이 항상 참이 되고 뒤의 비밀번호 조건은 주석 처리됩니다.

`PreparedStatement`는 SQL 구조를 먼저 정해 두고, 값은 `?` 자리에 **데이터로만** 전달합니다. 입력에 따옴표나 SQL 키워드가 들어 있어도 문자열 값 하나로 취급되므로 쿼리 구조가 바뀌지 않습니다.

## 해설
### 위험한 코드

```java
String sql = "SELECT * FROM users WHERE login_id = '" + loginId
           + "' AND password_hash = '" + hash + "'";
```

`loginId`에 `admin' --`를 넣으면 실제로 실행되는 SQL은 다음과 같습니다.

```sql
SELECT * FROM users WHERE login_id = 'admin' --' AND password_hash = '...'
```

`--` 뒤는 주석이 되어 비밀번호 확인이 사라집니다. 같은 방법으로 다른 테이블을 조회하거나 데이터를 지우는 쿼리를 끼워 넣을 수도 있습니다.

![빈칸에 손글씨를 이어 쓰게 한 주문서는 손님이 지시문을 덧붙여 내용이 바뀌고, 정해진 칸에 값만 적는 양식은 같은 글이 그냥 이름 값으로 처리되는 비교 그림](../images/database-sql-injection-prepared-statement.png)

이어 쓰는 주문서는 문자열을 더해 만든 SQL, 칸이 정해진 양식은 PreparedStatement에 대응하는 비유입니다. 칸 안의 글은 값으로만 읽힙니다.

### PreparedStatement로 고치기

```java
String sql = "SELECT * FROM users WHERE login_id = ? AND password_hash = ?";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, loginId);
    ps.setString(2, hash);
    ResultSet rs = ps.executeQuery();
}
```

`admin' --`를 넣어도 "아이디가 정확히 `admin' --`인 사용자"를 찾을 뿐입니다. JPA의 `:name` 파라미터나 MyBatis의 `#{}`도 같은 방식으로 값을 바인딩합니다. 반면 MyBatis의 `${}`는 문자열을 그대로 이어 붙이므로 주의해야 합니다.

### 바인딩할 수 없는 부분

`?`에는 값만 넣을 수 있고, 테이블 이름, 컬럼 이름, `ORDER BY` 방향 같은 SQL 구조는 넣을 수 없습니다. 정렬 기준을 사용자에게 받는다면, 허용 목록에 있는 값인지 코드에서 확인한 뒤 고정된 문자열로 바꿔 넣어야 합니다.

```java
String column = switch (sort) {
    case "latest" -> "created_at";
    case "price"  -> "price";
    default -> throw new IllegalArgumentException("지원하지 않는 정렬");
};
```

### 기억할 점

- 따옴표를 직접 이스케이프하는 방식은 놓치는 경우가 생기기 쉬우므로, 값은 항상 파라미터 바인딩으로 전달합니다.
- 애플리케이션이 쓰는 DB 계정에는 필요한 권한만 주어, 문제가 생겨도 피해 범위를 줄입니다.

### 참고 자료

- [OWASP Cheat Sheet — SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Oracle Java Tutorials — Using Prepared Statements](https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html)
