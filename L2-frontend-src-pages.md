# 📦 frontend/src/pages

## 📦 frontend/src/pages

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/pages`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: `app.tsx`의 Routes에 매핑되는 화면 단위. URL 하나 = Page 하나가 원칙.

**한 줄 요약**: HashRouter의 각 경로에 대응하는 화면 컴포넌트 모음. API 호출 + 상태 관리 + 컴포넌트 조립을 담당.

**포함된 파일**

| 파일명 | URL 매핑 | 역할 |
|--------|---------|------|
| `home-page.tsx` | `/` | Global/Your/Tag 3종 피드 + Pagination + 사이드바 (인기 태그) |
| `login-page.tsx` | `/login` | 이메일/비밀번호 로그인 폼 |
| `register-page.tsx` | `/register` | username/email/password 회원가입 폼 |
| `settings-page.tsx` | `/settings` | 프로필 편집 + 로그아웃 |
| `editor-page.tsx` | `/editor` 또는 `/editor/:slug` | Article 작성/편집 (둘이 같은 컴포넌트, slug 유무로 분기) |
| `article-page.tsx` | `/article/:slug` | Article 본문 + 댓글 + 작성자라면 편집/삭제 |
| `profile-page.tsx` | `/profile/:username[/favorites]` | 사용자 프로필 + 작성/좋아요한 글 목록 |

**🔄 파일 간 호출 흐름**

```
app.tsx Routes
  ├─ HomePage     → api/articles (list/feed) + api/tags + components/{ArticlePreview, Pagination, state/*}
  ├─ LoginPage    → api/auth.loginApi + hooks/useAuth.login
  ├─ RegisterPage → api/auth.registerApi + hooks/useAuth.login
  ├─ SettingsPage → api/auth.updateUserApi + hooks/useAuth.{login, logout}
  ├─ EditorPage   → api/articles.{createArticleApi, updateArticleApi, getArticleApi}
  ├─ ArticlePage  → api/articles.{getArticleApi, deleteArticleApi} + api/comments.* + marked
  └─ ProfilePage  → api/profiles.* + api/articles.listArticlesApi
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Single Responsibility per Route | 1 파일 = 1 화면 | 라우팅이 곧 파일 트리. URL을 보고 어떤 파일을 열어야 할지 즉시 알 수 있음. |
| Cancellation Flag | `let cancelled = false; ... cleanup: cancelled = true` | useEffect에서 비동기 응답이 도착할 때 컴포넌트가 이미 unmount됐으면 setState를 건너뛰는 패턴. React 18+ StrictMode 더블 호출에 안전. |
| Form-as-Page (controlled) | LoginPage, RegisterPage, EditorPage, SettingsPage | useState로 입력값을 들고 onSubmit으로 API 호출. React Hook Form 같은 외부 라이브러리 미사용 (학습용 단순함). |
| Embedded Sub-components | `article-page.tsx`의 `<CommentSection>`, `<CommentCard>` | 한 페이지에서만 쓰는 sub-UI는 같은 파일 안에 함수 컴포넌트로 정의. 분리할 가치가 없는 작은 단위. |
| Tab via Route | `profile-page.tsx`의 `/profile/:u` vs `/profile/:u/favorites` | 탭 전환을 URL로 표현 — 새로고침/공유에 안전. `useLocation()`으로 현재 탭 판정. |

**의존 관계**

- 사용하는 내부: `@/api/*`, `@/hooks/use-auth`, `@/components/*`, `@/components/state/*`, `@/utils/*`, `@/constants`
- 사용하는 외부: `react-router-dom` (`useNavigate`, `useParams`, `useLocation`, `Link`), `marked` (article-page)
- 사용되는 곳: `app.tsx`의 `<Routes>`만
