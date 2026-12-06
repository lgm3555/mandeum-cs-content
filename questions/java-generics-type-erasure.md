---
date: 2026-12-07
slug: java-generics-type-erasure
title: 제네릭과 타입 소거
---

## 질문
Java에서 문자열 리스트와 정수 리스트 객체를 만든 뒤 두 객체의 getClass() 결과를 == 로 비교하면 true일까요, false일까요? 그 이유는 무엇인가요?

## 정답
`true`입니다. Java 제네릭의 타입 인자는 컴파일러가 타입 검사에 사용한 뒤 바이트코드에서 지웁니다. 이를 타입 소거(type erasure)라고 합니다. 그래서 실행 중에는 두 객체 모두 같은 `ArrayList` 클래스입니다.

잘못된 타입을 넣는 코드는 컴파일 단계에서 막히고, 꺼낼 때 필요한 형변환은 컴파일러가 대신 넣어 줍니다.

## 해설
### 실행 중에는 같은 클래스예요

```java
List<String> names = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
System.out.println(names.getClass() == numbers.getClass()); // true
```

### 검사는 컴파일러가 해요

```java
List<String> names = new ArrayList<>();
names.add("가");
names.add(123);          // 컴파일 오류
String first = names.get(0); // 직접 형변환하지 않아도 됨
```

컴파일러는 `List<String>`이라는 선언을 보고 `String`이 아닌 값을 넣는 코드를 거부합니다. 통과한 코드는 바이트코드에서 `List`와 `Object`로 바뀌고, `get` 결과에는 `(String)` 형변환이 자동으로 들어갑니다.

![컴파일 시점에는 검사원이 List<String> 문에서 숫자 상자를 막고, 실행 시점 창고에서는 상자 라벨이 List로만 남아 작업자가 타입을 알 수 없는 그림](../images/java-generics-type-erasure.png)

문 앞의 검사원은 컴파일러, 창고의 작업자는 실행 중의 JVM에 대응하는 비유입니다. 타입 검사는 들어올 때 끝나고, 실행 중에는 상자에 원래 타입 정보가 남아 있지 않습니다.

### 지워지기 때문에 안 되는 것들

실행 중에는 `T`가 무엇이었는지 알 수 없어서 아래 코드는 컴파일되지 않습니다.

```java
<T> void example(Object value) {
    if (value instanceof T) { }   // 불가
    T item = new T();             // 불가
    T[] array = new T[10];        // 불가
}
```

같은 이유로 `List<String>`과 `List<Integer>`를 받는 메서드 두 개를 오버로딩할 수도 없습니다. 소거 후에는 두 메서드의 매개변수가 모두 `List`가 되기 때문입니다.

### 왜 이렇게 만들었을까요?

제네릭은 Java 5에서 추가됐습니다. 이미 배포된 제네릭 이전 코드와 라이브러리가 그대로 동작하도록, 런타임 클래스 구조를 바꾸지 않고 컴파일러 기능으로 넣은 것입니다.

### 기억할 점

- 원시 타입(raw type) `List`를 쓰면 컴파일러 검사가 꺼져 잘못된 값이 섞일 수 있습니다. 경고를 무시하지 마세요.
- 실행 중에 타입이 꼭 필요하다면 `Class<T>`를 매개변수로 함께 받는 방식을 사용합니다.

### 참고 자료

- [Oracle Java Tutorials — Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [Oracle Java Tutorials — Restrictions on Generics](https://docs.oracle.com/javase/tutorial/java/generics/restrictions.html)
