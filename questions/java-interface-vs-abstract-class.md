---
date: 2026-12-09
slug: java-interface-vs-abstract-class
title: 인터페이스와 추상 클래스
---

## 질문
Java 8부터 인터페이스에도 `default` 메서드로 구현을 넣을 수 있습니다. 그렇다면 인터페이스와 추상 클래스는 이제 무엇이 다르며, 각각 언제 쓰는 것이 좋을까요?

## 정답
가장 큰 차이는 **상태(인스턴스 필드)와 상속 개수**입니다. 추상 클래스는 인스턴스 필드와 생성자를 가질 수 있지만, 클래스는 하나만 상속할 수 있습니다. 인터페이스는 인스턴스 필드를 가질 수 없고(상수만 가능), 한 클래스가 여러 개를 구현할 수 있습니다.

그래서 "무엇을 할 수 있는가"라는 역할(능력)을 정의할 때는 인터페이스를, 공통 상태와 기본 동작을 공유하는 가까운 클래스 묶음의 뼈대를 만들 때는 추상 클래스를 씁니다.

## 해설
### 코드로 비교하기

```java
interface Flyable {
    void fly();
    default void land() { System.out.println("착륙"); }
}

abstract class Animal {
    protected final String name;           // 상태
    protected Animal(String name) { this.name = name; }
    abstract void sound();
    void introduce() { System.out.println("나는 " + name); }
}

class Bird extends Animal implements Flyable {
    Bird() { super("새"); }
    void sound() { System.out.println("짹짹"); }
    public void fly() { System.out.println("날기"); }
}
```

`Bird`는 `Animal` 하나만 상속하지만, `Flyable` 외에 다른 인터페이스도 얼마든지 함께 구현할 수 있습니다.

![새 캐릭터가 동물 설계도 하나만 물려받는 굵은 선과, 날기·헤엄 자격증 배지 여러 개를 함께 다는 모습을 비교한 그림](../images/java-interface-vs-abstract-class.png)

설계도는 상태와 기본 구조를 물려주는 추상 클래스, 배지는 할 수 있는 일을 약속하는 인터페이스에 대응하는 비유입니다. 설계도는 하나만, 배지는 여러 개 달 수 있습니다.

### default 메서드가 생긴 이유

`default` 메서드는 이미 많은 클래스가 구현한 인터페이스에 새 메서드를 추가하면서도 기존 구현체를 깨지 않기 위해 도입됐습니다. `Collection`에 `stream()`이 추가된 것이 대표적인 예입니다. 상태가 없으므로 다른 추상 메서드를 조합한 동작 정도만 담을 수 있습니다.

### 고르는 기준

- 서로 관계없는 클래스에 같은 능력을 부여할 때(`Comparable`, `Runnable`): 인터페이스
- 여러 역할을 한 클래스에 조합할 때: 인터페이스
- 하위 클래스들이 필드·생성자·protected 메서드를 공유할 때: 추상 클래스

### 기억할 점

- 두 인터페이스가 같은 이름의 `default` 메서드를 제공하면, 구현 클래스에서 직접 재정의해 충돌을 해결해야 합니다.
- 처음에는 인터페이스로 역할을 정의하고, 공통 구현이 생기면 그 인터페이스를 구현하는 추상 클래스를 두는 방식도 자주 쓰입니다.

### 참고 자료

- [Oracle Java Tutorials — Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Oracle Java Tutorials — Default Methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)
