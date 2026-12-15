---
date: 2026-12-23
slug: java-volatile-visibility
title: volatile과 메모리 가시성
---

## 질문
한 스레드가 boolean 플래그가 false가 될 때까지 반복문을 돌고, 다른 스레드가 플래그를 false로 바꿨는데도 반복문이 끝나지 않을 수 있습니다. 왜 그럴까요? volatile을 붙이면 무엇이 달라지나요?

## 퀴즈
1. volatile을 붙이면 다른 스레드가 쓴 최신 값의 가시성이 보장되지만, count++ 같은 복합 연산의 원자성까지 보장하지는 않는다
2. volatile을 붙이면 해당 변수를 사용하는 모든 메서드가 자동으로 synchronized 잠금 상태가 된다
3. 반복문이 안 끝나는 이유는 boolean이 기본 타입이라 힙 메모리에 저장되지 않기 때문이다
정답: 1

## 정답
Java 메모리 모델은 동기화 없이 다른 스레드가 쓴 값을 **언제 보게 될지 보장하지 않습니다**. JIT 컴파일러가 반복문 안에서 바뀌지 않는 것처럼 보이는 플래그 읽기를 반복문 밖으로 끌어내는 최적화를 하면, 그 스레드는 처음 읽은 값만 계속 사용할 수 있습니다.

필드에 `volatile`을 붙이면 그 필드에 쓴 값은 이후 그 필드를 읽는 다른 스레드에게 **반드시 보이도록** 보장됩니다. 그래서 플래그를 바꾸면 반복문이 끝납니다. 다만 `volatile`은 가시성을 보장할 뿐, `count++` 같은 복합 연산을 원자적으로 만들어 주지는 않습니다.

## 해설
### 끝나지 않을 수 있는 코드

```java
class Worker {
    boolean running = true;   // volatile 없음

    void run() {
        while (running) {
            // 작업
        }
        System.out.println("종료");
    }

    void stop() {
        running = false;      // 다른 스레드에서 호출
    }
}
```

환경에 따라 잘 끝나기도 해서 더 찾기 어려운 버그입니다. 반복문 안에서 `running`을 바꾸는 코드가 없으므로, 최적화된 코드는 `running`을 한 번만 읽고 무한히 돌 수 있습니다.

![왼쪽은 달리는 사람이 손에 든 running = true 메모만 보느라 멀리 바뀐 false 표지판을 못 보고 계속 달리고, 오른쪽은 공용 게시판의 running = false를 확인해 멈추는 비교 그림](../images/java-volatile-visibility.png)

손에 든 메모는 스레드가 예전에 읽어 둔 값, 공용 게시판은 volatile 필드에 대응하는 비유입니다. volatile 필드는 매번 다른 스레드가 쓴 최신 값을 확인합니다.

### volatile로 고치기

```java
volatile boolean running = true;
```

`volatile` 필드에 쓰기는 그 뒤에 같은 필드를 읽는 모든 스레드에게 보입니다. 또 `volatile` 쓰기 이전에 한 다른 쓰기들도 그 값을 읽은 스레드에게 함께 보이도록 순서가 보장됩니다(happens-before 관계).

### volatile로 부족한 경우

```java
volatile int count = 0;
count++; // 읽기 → 더하기 → 쓰기, 세 단계
```

두 스레드가 같은 값을 읽고 각자 더해 쓰면 갱신 하나가 사라집니다. 10월 9일의 경쟁 상태 질문과 같은 문제입니다. 이때는 `AtomicInteger`나 `synchronized`를 써야 합니다.

### 기억할 점

- 한 스레드만 쓰고 여러 스레드가 읽는 상태 플래그에는 `volatile`이 잘 맞습니다.
- 여러 값을 함께 바꾸거나 읽고-수정하고-쓰는 동작은 락이나 원자 클래스가 필요합니다.

### 참고 자료

- [The Java Language Specification — Memory Model (17.4)](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4)
- [Oracle Java Tutorials — Atomic Access](https://docs.oracle.com/javase/tutorial/essential/concurrency/atomic.html)
