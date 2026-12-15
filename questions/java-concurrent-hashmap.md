---
date: 2026-12-28
slug: java-concurrent-hashmap
title: HashMap과 ConcurrentHashMap
---

## 질문
여러 스레드가 하나의 HashMap에 동시에 값을 넣으면 어떤 문제가 생길 수 있나요? ConcurrentHashMap으로 바꾸면 모든 동시성 문제가 해결될까요?

## 퀴즈
1. ConcurrentHashMap으로 바꾸기만 하면 get 후 put을 나눠 써도 항상 원자적으로 처리된다
2. ConcurrentHashMap은 맵 전체에 단일 락을 걸어 모든 읽기와 쓰기를 한 스레드씩 순차 실행한다
3. ConcurrentHashMap은 개별 연산만 안전하므로 get+put 같은 복합 갱신은 merge·compute 같은 원자적 메서드를 써야 한다
정답: 3

## 정답
`HashMap`은 여러 스레드의 동시 수정을 고려하지 않았습니다. 동시에 `put`하면 한쪽의 값이 사라지거나, 크기 정보가 틀어지거나, 내부 구조가 망가져 조회 결과를 믿을 수 없게 됩니다.

`ConcurrentHashMap`은 `put`, `get` 같은 **개별 연산**을 스레드에 안전하게 만들어 줍니다. 하지만 `get`으로 읽고 `put`으로 다시 쓰는 것처럼 **여러 연산을 조합**하면 그 사이에 다른 스레드가 끼어들 수 있습니다. 이때는 `merge`, `compute`, `putIfAbsent` 같은 원자적 메서드를 써야 합니다.

## 해설
### 조합하면 안전하지 않아요

```java
Map<String, Integer> counts = new ConcurrentHashMap<>();

// 두 스레드가 동시에 실행하면 갱신 하나가 사라질 수 있음
Integer old = counts.get("apple");
counts.put("apple", old == null ? 1 : old + 1);
```

두 스레드가 모두 `old = 3`을 읽고 각자 4를 넣으면, 두 번 더했는데 결과는 4입니다. 각 메서드는 안전해도 "읽고 → 계산하고 → 쓰기" 전체는 하나의 연산이 아니기 때문입니다.

![두 직원이 같은 사과 개수 3을 읽고 각자 4라고 적어 하나가 사라지는 장면과, 한 번에 더하기 버튼으로 차례대로 5가 되는 장면의 비교 그림](../images/java-concurrent-hashmap.png)

각자 읽고 계산해 덮어쓰면 갱신 하나가 사라집니다. merge 같은 원자적 메서드는 읽기부터 쓰기까지를 한 번에 처리해 차례대로 반영합니다.

### 원자적 메서드로 고치기

```java
counts.merge("apple", 1, Integer::sum);
// 또는
counts.compute("apple", (key, old) -> old == null ? 1 : old + 1);
```

`merge`와 `compute`는 해당 키에 대한 읽기부터 쓰기까지를 한 번에 처리합니다. 다른 스레드는 그 키의 갱신이 끝날 때까지 끼어들 수 없습니다.

### Collections.synchronizedMap과 무엇이 다를까요?

`synchronizedMap`은 맵 전체에 락 하나를 걸어, 한 번에 한 스레드만 접근할 수 있습니다. `ConcurrentHashMap`은 읽기는 대부분 락 없이 처리하고, 쓰기도 버킷 단위로 잠가 서로 다른 키는 동시에 수정할 수 있어 동시 접근이 많을 때 유리합니다.

### 기억할 점

- `ConcurrentHashMap`은 키와 값에 `null`을 허용하지 않습니다. `get`의 `null`이 "없음"을 뜻하도록 하기 위해서입니다.
- `compute`에 넘기는 함수는 짧게 유지합니다. 실행되는 동안 같은 버킷의 다른 갱신이 기다리며, 함수 안에서 같은 맵을 수정하면 안 됩니다.
- `size()`는 동시에 수정되는 중에는 근사값일 수 있습니다.

### 참고 자료

- [Java SE API — ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
