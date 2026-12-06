---
date: 2026-12-15
slug: java-static-keyword
title: static 필드와 메서드
---

## 질문
클래스에 static 필드를 두고 객체를 여러 개 만든 뒤, 한 객체에서 그 값을 바꾸면 다른 객체에서는 어떻게 보이나요? 그리고 static 메서드 안에서 인스턴스 필드를 바로 쓸 수 없는 이유는 무엇인가요?

## 정답
static 필드는 객체마다 따로 생기지 않고 **클래스에 하나만** 존재합니다. 그래서 어느 객체를 통해 바꾸든 모든 객체가 바뀐 같은 값을 봅니다.

static 메서드는 객체 없이 `클래스명.메서드()`로 호출할 수 있습니다. 호출할 때 특정 객체(`this`)가 정해져 있지 않으므로, 어느 객체의 인스턴스 필드를 말하는지 알 수 없어 바로 쓸 수 없습니다.

## 해설
### 하나를 함께 쓰는 static 필드

```java
class Counter {
    static int total = 0; // 클래스에 하나
    int mine = 0;         // 객체마다 하나

    void click() {
        total++;
        mine++;
    }
}

Counter a = new Counter();
Counter b = new Counter();
a.click();
b.click();
System.out.println(Counter.total); // 2
System.out.println(a.mine);        // 1
```

`total`은 두 객체가 함께 쓰는 값이라 2가 되고, `mine`은 각자 1입니다.

![교실 벽에 걸린 하나의 공용 칠판 숫자를 학생 두 명이 함께 올리고, 각 학생 책상에는 자기만의 공책 숫자가 따로 있는 그림](../images/java-static-keyword.png)

교실 칠판은 클래스에 하나뿐인 static 필드, 각자의 공책은 객체마다 따로 있는 인스턴스 필드에 대응하는 비유입니다.

### static 메서드에는 this가 없어요

```java
class Counter {
    int mine = 0;
    static void reset() {
        mine = 0; // 컴파일 오류: 어느 객체의 mine인지 모름
    }
}
```

인스턴스 필드를 다루려면 객체를 매개변수로 받거나, 인스턴스 메서드로 만들어야 합니다. 반대로 인스턴스 메서드에서는 static 필드와 메서드를 자유롭게 쓸 수 있습니다.

### 어디에 쓰면 좋을까요?

- `Math.max()`처럼 객체 상태와 무관한 유틸리티 메서드
- `static final`로 선언한 상수
- 객체를 만드는 정적 팩토리 메서드(`List.of()` 등)

### 기억할 점

- 여러 스레드가 static 필드를 동시에 고치면 경쟁 상태가 생길 수 있습니다. 위 예시의 `total++`도 원자적이지 않습니다.
- 바뀌는 값을 static 필드에 두면 프로그램 어디서든 상태가 바뀔 수 있어 추적과 테스트가 어려워집니다. 가능하면 상수나 상태 없는 메서드에 씁니다.

### 참고 자료

- [Oracle Java Tutorials — Understanding Class Members](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)
