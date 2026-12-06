---
date: 2026-12-11
slug: java-overloading-overriding
title: 오버로딩과 오버라이딩
---

## 질문
Java의 오버로딩(overloading)과 오버라이딩(overriding)은 어떻게 다른가요? 부모 타입 변수에 자식 객체를 담고 메서드를 호출하면, 두 경우에 각각 어떤 메서드가 실행되나요?

## 정답
**오버로딩**은 한 클래스 안에서 이름은 같고 매개변수 목록이 다른 메서드를 여러 개 만드는 것입니다. 어떤 메서드를 부를지는 컴파일할 때 인자의 **선언 타입**을 보고 정해집니다.

**오버라이딩**은 자식 클래스가 부모의 메서드를 같은 시그니처로 다시 구현하는 것입니다. 어떤 구현이 실행될지는 실행할 때 변수에 담긴 **실제 객체**를 보고 정해집니다. 그래서 부모 타입 변수에 자식 객체를 담아 호출하면, 오버라이딩된 자식의 메서드가 실행됩니다.

## 해설
### 오버라이딩: 실제 객체가 결정해요

```java
class Animal {
    void sound() { System.out.println("..."); }
}
class Dog extends Animal {
    @Override
    void sound() { System.out.println("멍멍"); }
}

Animal a = new Dog();
a.sound(); // 멍멍
```

변수 타입은 `Animal`이지만 실제 객체는 `Dog`이므로 `Dog`의 `sound()`가 실행됩니다. 이를 동적 바인딩이라고 하며, 다형성의 핵심입니다.

![Animal 이름표를 단 상자 안에서 강아지가 멍멍 짖는 오버라이딩 장면과, 접수원이 상자 겉의 Animal 이름표만 보고 동물 창구로 안내하는 오버로딩 장면의 비교 그림](../images/java-overloading-overriding.png)

상자 겉의 이름표는 변수의 선언 타입, 상자 안의 강아지는 실제 객체입니다. 오버라이딩은 상자를 열어 실제 객체를 보고, 오버로딩은 겉의 이름표만 보고 결정합니다.

### 오버로딩: 선언 타입이 결정해요

```java
class Printer {
    void print(Animal a) { System.out.println("동물"); }
    void print(Dog d)    { System.out.println("강아지"); }
}

Animal a = new Dog();
new Printer().print(a); // 동물
```

실제 객체는 `Dog`이지만, 컴파일러는 `a`의 선언 타입인 `Animal`을 보고 `print(Animal)`을 고릅니다. 오버로딩은 실행 중의 객체 타입을 다시 확인하지 않습니다.

### 오버라이딩의 규칙

- 메서드 이름과 매개변수 목록이 같아야 합니다. 반환 타입은 같거나 더 구체적인 하위 타입이어야 합니다.
- 접근 범위를 좁힐 수 없습니다. 부모가 `public`이면 자식도 `public`이어야 합니다.
- `static`, `private`, `final` 메서드는 오버라이딩되지 않습니다.

### 기억할 점

- `@Override`를 붙이면 매개변수 타입을 잘못 써서 의도치 않게 오버로딩이 되는 실수를 컴파일러가 잡아 줍니다.
- 반환 타입만 다르고 매개변수가 같은 메서드는 오버로딩할 수 없습니다.

### 참고 자료

- [Oracle Java Tutorials — Overriding and Hiding Methods](https://docs.oracle.com/javase/tutorial/java/IandI/override.html)
- [Oracle Java Tutorials — Defining Methods (Overloading)](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)
