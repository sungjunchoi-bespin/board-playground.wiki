# 🔬 frontend/src/api/articles.ts

## 🔬 frontend/src/api/articles.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/articles.ts`
> 리뷰 기준: #6 설계, #7 기능성, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: Article 도메인 — CRUD (4개) + list/feed (2개) + favorite/unfavorite (2개) = 총 8개 endpoint. 본 프로젝트에서 가장 큰 API 모듈.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 핵심 도메인. HomePage, ArticlePage, EditorPage, ProfilePage 모두 이 모듈 의존.
**L2 패키지에서**: `api/`의 Article 도메인.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/home-page.tsx` | 호출 | listArticlesApi, feedArticlesApi |
| `pages/article-page.tsx` | 호출 | getArticleApi, deleteArticleApi |
| `pages/editor-page.tsx` | 호출 | createArticleApi, updateArticleApi, getArticleApi |
| `pages/profile-page.tsx` | 호출 | listArticlesApi (author/favorited 필터) |
| `components/article-preview.tsx` | 타입 의존 | `Article` import |
| `components/favorite-button.tsx` | 호출 | favoriteArticleApi, unfavoriteArticleApi |

---

### 0. import + 타입

```typescript
import apiClient from "./client";

export interface Article {
  slug: string; title: string; description: string; body: string;
  tagList: string[]; createdAt: string; updatedAt: string;
  favorited: boolean; favoritesCount: number;
  author: { username: string; bio: string | null; image: string | null; following: boolean };
}

export interface CreateArticleFields { title: string; description: string; body: string; tagList: string[]; }
export interface UpdateArticleFields { title?: string; description?: string; body?: string; }
export interface ListArticlesParams { tag?: string; author?: string; favorited?: string; limit?: number; offset?: number; }
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 3~9 | `Article` export | 가장 자주 사용되는 도메인 모델 |
| 11 | `CreateArticleFields` — 모든 필드 required | 신규 작성 시 다 필요 |
| 12 | `UpdateArticleFields` — 모든 필드 optional + tagList 제외 | 편집 시 일부만 보낼 수 있음. RealWorld는 tag 편집 불허. |
| 13 | `ListArticlesParams` — 모든 필드 optional | 빈 객체로 호출하면 전체 글 목록 |

---

### 1. `createArticleApi(fields)` / `getArticleApi(slug)` / `updateArticleApi(slug, fields)` / `deleteArticleApi(slug)`

```typescript
export async function createArticleApi(fields: CreateArticleFields): Promise<Article> {
  const { data } = await apiClient.post<ArticleResponse>("/articles", { article: fields });
  return data.article;
}
export async function getArticleApi(slug: string): Promise<Article> {
  const { data } = await apiClient.get<ArticleResponse>(`/articles/${slug}`);
  return data.article;
}
export async function updateArticleApi(slug: string, fields: UpdateArticleFields): Promise<Article> {
  const { data } = await apiClient.put<ArticleResponse>(`/articles/${slug}`, { article: fields });
  return data.article;
}
export async function deleteArticleApi(slug: string): Promise<void> {
  await apiClient.delete(`/articles/${slug}`);
}
```

| 함수 | 메서드 | 경로 | 반환 | 비고 |
|------|--------|------|------|------|
| create | POST | `/articles` | Article (slug 채워짐) | 백엔드가 title → slug 변환 |
| get | GET | `/articles/${slug}` | Article | 단건 |
| update | PUT | `/articles/${slug}` | Article | partial fields. body 변경 가능. |
| delete | DELETE | `/articles/${slug}` | void | 204 |

---

### 2. `listArticlesApi(params)` / `feedArticlesApi(limit, offset)`

```typescript
export async function listArticlesApi(params: ListArticlesParams = {}): Promise<ArticlesListResponse> {
  const { data } = await apiClient.get<ArticlesListResponse>("/articles", { params });
  return data;
}
export async function feedArticlesApi(limit = 10, offset = 0): Promise<ArticlesListResponse> {
  const { data } = await apiClient.get<ArticlesListResponse>("/articles/feed", { params: { limit, offset } });
  return data;
}
```

| 함수 | 경로 | 차이점 |
|------|------|--------|
| listArticles | `/articles` | 공개. 필터 (tag/author/favorited) 가능. 비로그인도 호출 가능. |
| feedArticles | `/articles/feed` | 인증 필요. 내가 팔로우한 사람들의 글만. |

unwrap을 안 한 이유: `articlesCount`까지 같이 반환해야 페이지네이션 계산이 가능. data 통째 return.

---

### 3. `favoriteArticleApi(slug)` / `unfavoriteArticleApi(slug)`

```typescript
export async function favoriteArticleApi(slug: string): Promise<Article> {
  const { data } = await apiClient.post<ArticleResponse>(`/articles/${slug}/favorite`);
  return data.article;
}
export async function unfavoriteArticleApi(slug: string): Promise<Article> {
  const { data } = await apiClient.delete<ArticleResponse>(`/articles/${slug}/favorite`);
  return data.article;
}
```

| 함수 | 메서드 | 의미 |
|------|--------|------|
| favorite | POST | ♥ 추가 (favoritesCount +1) |
| unfavorite | DELETE | ♥ 해제 (favoritesCount -1) |

응답으로 갱신된 Article을 받아 favorited/favoritesCount 동기화.

---

### 💡 주니어 팁

- **slug 기반 라우팅**: ID 대신 사람이 읽을 수 있는 slug 사용. URL이 의미 있고 SEO에 좋음. 백엔드가 title 중복을 처리.
- **listArticles는 unwrap 안 함**: `articlesCount`까지 필요해서 객체 통째 반환. 다른 함수와 패턴이 다르지만 사유 있음.
- **filter 직교성**: `listArticlesApi({tag: 'react', author: 'jihye'})`처럼 여러 필터 동시 가능 (백엔드 합의).
