---
date: 2026-12-21
slug: java-stream-lazy-evaluation
title: 스트림의 지연 연산
---

## 질문
Java 스트림에 filter와 map만 연결하고 마지막에 collect 같은 최종 연산을 호출하지 않으면, filter 안에 넣은 출력문은 실행될까요? 스트림은 요소를 어떤 순서로 처리하나요?

## 퀴즈
1. filter가 호출되는 즉시 전체 요소를 먼저 걸러낸 뒤 map으로 넘긴다
2. 최종 연산이 없으면 실행되지 않으며, 실행될 때는 요소 하나씩 파이프라인 전체를 통과한다
3. 최종 연산 없이도 별도 스레드에서 비동기로 실행되며, 모든 단계가 병렬로 처리된다
정답: 2

## 정답
실행되지 않습니다. `filter`, `map` 같은 **중간 연산**은 "이렇게 처리하겠다"는 계획만 쌓아 두고, `collect`, `forEach`, `findFirst` 같은 **최종 연산**이 호출될 때 비로소 실행됩니다. 이를 지연 연산(lazy evaluation)이라고 합니다.

실행될 때는 단계별로 전체를 한 번씩 도는 것이 아니라, **요소 하나가 파이프라인 전체를 통과한 뒤** 다음 요소로 넘어갑니다. 그래서 `findFirst`처럼 답이 나오면 멈추는 연산은 나머지 요소를 아예 처리하지 않을 수 있습니다.

## 해설
### 최종 연산이 없으면 아무 일도 없어요

```java
Stream.of(1, 2, 3)
      .filter(n -> {
          System.out.println("검사 " + n);
          return n % 2 == 1;
      });
// 아무것도 출력되지 않음
```

### 요소 하나씩 끝까지

```java
List.of(1, 2, 3, 4).stream()
    .filter(n -> { System.out.println("filter " + n); return n % 2 == 0; })
    .map(n -> { System.out.println("map " + n); return n * 10; })
    .findFirst();
```

```text
filter 1
filter 2
map 2
```

1은 걸러지고, 2가 `filter`와 `map`을 모두 통과하자 `findFirst`가 답을 얻어 멈춥니다. 3과 4는 검사조차 하지 않습니다.

![filter와 map 작업대가 있는 생산 라인에서 공 하나가 두 작업대를 모두 통과하자 findFirst 바구니가 받고 라인이 멈추며, 뒤의 공 3과 4는 대기 중인 그림](../images/java-stream-lazy-evaluation.png)

공 하나가 라인 전체를 통과한 뒤 다음 공이 출발합니다. 마지막 바구니가 원하는 결과를 받으면 라인이 멈추므로, 뒤의 공은 처리되지 않습니다.

### 왜 이렇게 동작할까요?

필요한 만큼만 처리하므로 불필요한 계산을 줄일 수 있습니다. 덕분에 `Stream.iterate(1, n -> n + 1)` 같은 무한 스트림도 `limit(10)`과 함께 쓰면 끝낼 수 있습니다.

### 주의할 점

- `sorted`처럼 모든 요소를 봐야 하는 중간 연산은 앞 단계의 요소를 모두 모은 뒤에야 다음으로 넘깁니다.
- 스트림은 한 번만 소비할 수 있습니다. 최종 연산을 한 스트림에 다시 호출하면 `IllegalStateException`이 납니다.
- 중간 연산 안에서 외부 변수를 바꾸는 부수 효과는 실행 시점과 횟수를 예측하기 어려워 피하는 것이 좋습니다.

### 참고 자료

- [Java SE API — java.util.stream 패키지 설명](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
