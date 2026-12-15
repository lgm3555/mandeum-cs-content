---
date: 2026-12-17
slug: java-optional
title: Optional을 올바르게 쓰는 법
---

## 질문
Java의 Optional은 어떤 문제를 해결하려고 만들어졌나요? 값을 꺼낼 때 isPresent()로 확인한 뒤 get()을 호출하는 방식은 왜 권장되지 않을까요?

## 퀴즈
1. 값이 없을 수 있음을 반환 타입으로 드러내기 위해서이며, isPresent()+get()은 null 검사와 다를 바 없고 실수하기 쉬워서
2. 모든 클래스 필드의 null을 자동으로 빈 문자열로 바꿔 주기 위해서이며, get()은 성능이 10배 느려서
3. 컬렉션의 크기를 줄이기 위해서이며, isPresent()는 Java 21에서 삭제되어서
정답: 1

## 정답
`Optional`은 메서드가 **결과가 없을 수도 있다**는 사실을 반환 타입으로 드러내기 위해 만들어졌습니다. `null`을 반환하면 호출하는 쪽이 확인을 잊기 쉽지만, `Optional<User>`를 받으면 비어 있는 경우를 처리해야 한다는 것이 타입에 보입니다.

`isPresent()` 다음 `get()`은 결국 `null` 확인과 같은 구조라서 장점이 거의 없고, 확인을 빼먹으면 `NoSuchElementException`이 납니다. `orElse`, `orElseThrow`, `map`, `ifPresent`처럼 비어 있는 경우까지 한 번에 표현하는 메서드를 쓰는 것이 좋습니다.

## 해설
### null 확인과 다를 바 없는 코드

```java
Optional<User> user = repository.findById(id);
if (user.isPresent()) {
    return user.get().getName();
}
return "손님";
```

### 의도를 드러내는 코드

```java
String name = repository.findById(id)
        .map(User::getName)
        .orElse("손님");

User user = repository.findById(id)
        .orElseThrow(() -> new UserNotFoundException(id));
```

값이 있으면 변환하고, 없으면 기본값이나 예외로 처리하는 흐름이 한 줄에 담깁니다.

![택배 상자에 비어 있을 수 있음 표시가 붙어 있고, 상자가 차 있으면 선물을 꺼내고 비어 있으면 기본 선물로 바꿔 주는 두 갈래 컨베이어 그림](../images/java-optional.png)

표시가 붙은 상자는 Optional입니다. 받는 쪽은 상자가 비어 있을 수 있다는 것을 알고, 비어 있을 때의 처리까지 한 번에 정할 수 있습니다.

### orElse와 orElseGet의 차이

`orElse(값)`의 인자는 값이 있든 없든 **항상 먼저 계산**됩니다. 기본값을 만드는 비용이 크다면 필요할 때만 실행되는 `orElseGet(() -> ...)`을 씁니다.

```java
.orElse(createDefaultUser())        // 값이 있어도 createDefaultUser() 실행
.orElseGet(() -> createDefaultUser()) // 비어 있을 때만 실행
```

### 이렇게는 쓰지 마세요

- 필드나 메서드 매개변수 타입으로 쓰기: `Optional`은 주로 반환 타입용으로 설계됐습니다.
- 컬렉션을 `Optional`로 감싸기: 결과가 없으면 빈 리스트를 반환하는 편이 더 간단합니다.
- `Optional` 변수에 `null` 대입하기: 비어 있음은 `Optional.empty()`로 표현합니다.

### 기억할 점

- `Optional.of(null)`은 예외가 납니다. `null`일 수 있는 값은 `Optional.ofNullable()`로 감쌉니다.
- 꺼낼 때는 `get()` 대신 의미가 분명한 `orElseThrow()`를 쓰는 것이 좋습니다.

### 참고 자료

- [Java SE API — Optional](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
