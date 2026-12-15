---
date: 2026-12-30
slug: java-try-with-resources
title: try-with-resources로 자원 닫기
---

## 질문
파일이나 DB 연결 같은 자원을 finally 블록에서 직접 close()로 닫던 코드를 try-with-resources로 바꾸면 무엇이 좋아지나요? 자원을 여러 개 열면 어떤 순서로 닫히나요?

## 퀴즈
1. 선언한 순서 그대로 닫히며, close() 예외가 발생하면 본문 예외를 덮어쓴다
2. 예외 여부와 무관하게 자동으로 닫히고 본문 예외가 보존되며, 여러 자원은 선언의 역순으로 닫힌다
3. Closeable이 아닌 일반 객체도 모두 가비지 컬렉션 전에 즉시 메모리에서 해제된다
정답: 2

## 정답
`try (자원 선언) { ... }` 형태로 쓰면, 블록이 정상 종료되든 예외로 끝나든 **자동으로 `close()`가 호출**됩니다. `finally`에서 `null` 확인과 `close()`의 예외 처리를 직접 쓰지 않아도 되고, 닫기를 빠뜨리는 실수도 막아 줍니다.

또 본문에서 예외가 나고 `close()`에서도 예외가 나면, 본문의 예외를 그대로 던지고 `close()`의 예외는 **억제된 예외(suppressed)**로 붙여 줍니다. 자원을 여러 개 선언하면 **선언의 역순**으로 닫힙니다.

## 해설
### finally로 닫던 코드

```java
BufferedReader reader = null;
try {
    reader = new BufferedReader(new FileReader("data.txt"));
    return reader.readLine();
} finally {
    if (reader != null) {
        reader.close(); // 여기서 예외가 나면 본문의 예외가 가려짐
    }
}
```

본문에서 예외가 난 뒤 `close()`에서도 예외가 나면, `finally`의 예외가 본문의 예외를 덮어써 원래 원인을 잃어버립니다.

### try-with-resources로 바꾸기

```java
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    return reader.readLine();
}
```

`AutoCloseable`을 구현한 객체라면 무엇이든 선언할 수 있습니다. `close()`에서 난 예외는 `e.getSuppressed()`로 확인할 수 있습니다.

![문을 열고 들어간 순서대로 수도·전등·출입문이 켜지고, 방을 나갈 때는 자동 장치가 역순으로 수도, 전등, 출입문을 닫는 그림](../images/java-try-with-resources.png)

작업을 마치거나 도중에 넘어져도 자동 장치가 자원을 닫아 줍니다. 나중에 연 것부터 먼저 닫는 역순입니다.

### 여러 자원은 역순으로

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    // ...
}
// 닫히는 순서: rs → ps → conn
```

나중에 연 자원이 먼저 연 자원에 의존하는 경우가 많으므로, 역순으로 닫는 것이 자연스럽습니다. 두 번째 자원을 여는 중에 예외가 나도, 이미 열린 첫 번째 자원은 닫힙니다.

### 기억할 점

- Java 9부터는 이미 선언된 `final` 또는 사실상 `final`인 변수를 `try (reader) { }`처럼 넣을 수 있습니다.
- `new BufferedReader(new FileReader(...))`처럼 감싸서 한 번에 선언하면, 바깥 생성자가 실패할 때 안쪽 자원이 닫히지 않을 수 있습니다. 각각 따로 선언하면 더 안전합니다.

### 참고 자료

- [Oracle Java Tutorials — The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
