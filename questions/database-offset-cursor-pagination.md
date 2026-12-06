---
date: 2026-12-14
slug: database-offset-cursor-pagination
title: OFFSET 페이지네이션과 커서 페이지네이션
---

## 질문
게시글 목록을 LIMIT 20 OFFSET 100000처럼 뒤쪽 페이지로 갈수록 조회가 점점 느려졌습니다. 왜 그럴까요? 그리고 어떻게 개선할 수 있나요?

## 정답
`OFFSET 100000`은 앞의 10만 개 행을 건너뛰는 것이 아니라, **읽어서 버리는** 방식으로 동작합니다. 인덱스를 타더라도 10만 개를 차례로 지나간 뒤에야 20개를 돌려주므로, 페이지가 뒤로 갈수록 느려집니다.

마지막으로 본 행의 정렬 키를 기억해 두고 `WHERE id < 마지막_id`처럼 그다음부터 읽는 **커서(키셋) 페이지네이션**을 쓰면, 인덱스로 시작 지점에 바로 찾아갈 수 있어 페이지 위치와 상관없이 비슷한 속도를 유지합니다.

## 해설
### 두 방식 비교

```sql
-- OFFSET 방식: 앞의 100000개를 읽고 버림
SELECT id, title FROM posts
ORDER BY id DESC
LIMIT 20 OFFSET 100000;

-- 커서 방식: 이전 페이지의 마지막 id부터 이어서 읽음
SELECT id, title FROM posts
WHERE id < 873421
ORDER BY id DESC
LIMIT 20;
```

![왼쪽은 독자가 책을 첫 장부터 한 장씩 넘겨 끝없이 세며 지쳐 있고, 오른쪽은 책갈피가 꽂힌 쪽을 바로 펼쳐 다음 장을 읽는 비교 그림](../images/database-offset-cursor-pagination.png)

한 장씩 넘겨 세는 것은 OFFSET, 책갈피는 마지막으로 본 행의 키를 기억하는 커서에 대응하는 비유입니다. 책갈피가 있으면 앞부분을 다시 넘길 필요가 없습니다.

### OFFSET은 결과가 밀리기도 해요

사용자가 1페이지를 보는 사이 새 글이 하나 올라오면, 2페이지 요청 때 모든 글이 한 칸씩 밀립니다. 그래서 1페이지 마지막 글이 2페이지 첫 글로 다시 나타납니다. 커서 방식은 "이 글 다음부터"를 기준으로 하므로 이런 중복이나 누락이 줄어듭니다.

### 정렬 키가 겹칠 때

`created_at`처럼 같은 값이 여러 개 있을 수 있는 컬럼으로 정렬한다면, 고유한 컬럼을 함께 써서 순서를 확정해야 합니다.

```sql
SELECT id, title, created_at FROM posts
WHERE (created_at, id) < ('2026-12-01 10:00:00', 873421)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

이때 `(created_at, id)` 순서의 인덱스가 있어야 빠르게 동작합니다. 행 값 비교 문법은 PostgreSQL과 MySQL에서 지원하지만, 실행 계획으로 인덱스를 쓰는지 확인하는 것이 좋습니다.

### 기억할 점

- 커서 방식은 "37페이지로 바로 이동" 같은 기능을 만들기 어렵습니다. 무한 스크롤이나 "더 보기"에 잘 맞습니다.
- 데이터가 적고 페이지 번호 이동이 꼭 필요하다면 OFFSET 방식도 충분히 쓸 만합니다.

### 참고 자료

- [PostgreSQL Documentation — LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
- [Use The Index, Luke — Paging Through Results](https://use-the-index-luke.com/sql/partial-results/fetch-next-page)
