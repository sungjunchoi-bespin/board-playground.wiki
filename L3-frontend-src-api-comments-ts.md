# 🔬 frontend/src/api/comments.ts

## 🔬 frontend/src/api/comments.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/comments.ts`
> 리뷰 기준: #6 설계, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 댓글 도메인 — 목록 조회, 추가, 삭제 3개 endpoint. Article slug를 path parameter로 받음.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: Article의 sub-resource (`/articles/:slug/comments`). 글이 사라지면 댓글도 사라지는 종속 관계.
**L2 패키지에서**: `api/` 의 Comment 도메인.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/article-page.tsx` | 호출 | CommentSection이 list/add/delete 모두 사용 |

---

### 0. import + 타입

```typescript
import apiClient from "./client";

export interface Comment {
  id: number;
  createdAt: string;
  updatedAt: string;
  body: string;
  author: { username: string; bio: string; image: string; following: boolean };
}

interface CommentsResponse { comments: Comment[]; }
interface CommentResponse { comment: Comment; }
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 3~10 | `Comment` export — 호출자가 타입으로 사용 가능 | article-page.tsx에서 `Comment[]` 상태 관리 |
| 12 | `CommentsResponse` (복수) wrapper | 목록 응답 |
| 13 | `CommentResponse` (단수) wrapper | 단일 응답 |

---

### 1. `listCommentsApi(slug): Promise<Comment[]>`

```typescript
export async function listCommentsApi(slug: string): Promise<Comment[]> {
  const { data } = await apiClient.get<CommentsResponse>(`/articles/${slug}/comments`);
  return data.comments;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | template literal로 slug 삽입 | RealWorld는 slug 기반 — slug는 백엔드에서 URL-safe하게 생성 |
| 3 | unwrap | `{comments: [...]}` → `[...]` |

---

### 2. `addCommentApi(slug, body): Promise<Comment>`

```typescript
export async function addCommentApi(slug: string, body: string): Promise<Comment> {
  const { data } = await apiClient.post<CommentResponse>(
    `/articles/${slug}/comments`,
    { comment: { body } },
  );
  return data.comment;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | 2개 인자 — slug, body | id/createdAt 등은 서버가 채움 |
| 3 | request body 형식 `{comment: {body}}` | wrapper 컨벤션 |
| 5 | 응답으로 새 Comment 반환 | id가 채워진 상태로 즉시 UI에 prepend 가능 |

---

### 3. `deleteCommentApi(slug, id): Promise<void>`

```typescript
export async function deleteCommentApi(slug: string, id: number): Promise<void> {
  await apiClient.delete(`/articles/${slug}/comments/${id}`);
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | 반환값 void — 본문 사용 안 함 | DELETE는 보통 204 No Content |
| 2 | `id`는 path 마지막 segment | RESTful pattern |

---

### 💡 주니어 팁

- **slug + id 조합**: 댓글은 article 안에 nesting. slug 없이 id만으로는 못 찾음 (백엔드 라우팅 규칙).
- **삭제 후 본문 미수신**: 일부 백엔드는 삭제된 객체를 echo로 돌려주지만, RealWorld는 204. 그래서 호출자가 직접 state에서 filter로 제거.

### ❌ 흔한 실수

- `Comment` 타입을 `comment.ts` 같은 별도 파일에 분리하고 싶을 수 있지만, api/ 도메인 파일이 충분히 작을 때는 한 파일에 모아두는 것이 import 경로 단순화에 좋다. 본 프로젝트가 이 패턴.
