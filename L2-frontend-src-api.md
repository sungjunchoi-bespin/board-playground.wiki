# 📦 frontend/src/api

## 📦 frontend/src/api

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/api`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: 백엔드 REST API와의 경계 계층. UI(`pages/`, `components/`)는 이 디렉토리의 함수만 호출하고, axios나 fetch 같은 HTTP 라이브러리를 직접 다루지 않는다.

**한 줄 요약**: 도메인(article/auth/comment/profile/tag)별 endpoint 함수를 모아둔 데이터 게이트웨이.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `client.ts` | axios 인스턴스 + JWT 헤더 인터셉터 (모든 도메인 모듈이 공유) |
| `articles.ts` | Article CRUD + favorite/unfavorite + list/feed |
| `auth.ts` | login/register/getCurrentUser/updateUser |
| `comments.ts` | listComments/addComment/deleteComment |
| `profiles.ts` | getProfile/followUser/unfollowUser |
| `tags.ts` | getTags (전체 태그 목록) |

**🔄 파일 간 호출 흐름**

```
[pages/*, components/*]
        │
        ▼
articles.ts / auth.ts / comments.ts / profiles.ts / tags.ts
        │ (각각 default export 없음, named function export)
        ▼
client.ts (apiClient — axios.create({ baseURL: VITE_API_URL || "/api" }))
        │ request interceptor → getToken()으로 Authorization 헤더 부착
        ▼
[Backend REST API]
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Gateway/Adapter | 도메인별 파일 분리 | UI는 백엔드 endpoint 구조(`POST /articles/:slug/favorite` 등)를 몰라도 됨 — 함수 이름만 알면 호출 가능. 백엔드 URL 변경 시 한 파일만 고치면 된다. |
| Request Interceptor | `client.ts`의 `apiClient.interceptors.request.use` | 매 요청마다 JWT 토큰을 자동 부착. 호출자가 매번 헤더를 추가할 필요 없음. |
| Typed Response Unwrap | `const { data } = await apiClient.get<XResponse>(...)` + `return data.article` | RealWorld API는 `{ article: {...} }` 같은 wrapper로 응답을 감싸므로, 호출자가 한 번에 알맹이만 받도록 unwrap 처리. |

**의존 관계**

- 사용하는 외부: `axios`
- 사용하는 내부: `@/hooks/use-auth`의 `getToken` (client.ts에서만)
- 사용되는 곳: 거의 모든 `pages/*`, 일부 `components/*` (favorite-button.tsx)
