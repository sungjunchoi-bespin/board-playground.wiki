# 🏗️ board-playground (frontend) 전체 구조

## 🏗️ board-playground (frontend) 전체 구조

> Section: RealWorld Conduit 클론 · Level: L1 · Architecture
> 리뷰 기준: #4 PR 설명, #6 설계 검토
> 📌 v1 · 2026-05-20

**이 프로젝트가 하는 일**
- What: Medium 클론(RealWorld Conduit 스펙)을 React 19 + TypeScript + Vite로 구현한 SPA 프런트엔드.
- Why: 백엔드(Spring Boot 3.4 + Java 21, 별도 디렉토리)와 짝을 이루어 풀스택 학습/실험용 board-playground를 구성한다.

**전체 흐름**

```
[Browser]
  └─ HashRouter (main.tsx)
       └─ App (app.tsx) ─── Provider: useAuthProvider
            ├─ Header
            ├─ Routes:
            │   ├─ /          → HomePage          (Global/Your/Tag feed + Pagination)
            │   ├─ /login     → LoginPage
            │   ├─ /register  → RegisterPage
            │   ├─ /settings  → SettingsPage
            │   ├─ /editor    → EditorPage        (create/edit article)
            │   ├─ /article/:slug → ArticlePage   (read + comments + delete)
            │   └─ /profile/:username[/favorites] → ProfilePage
            └─ Footer
                          │
                          ▼
                  api/client.ts (axios + JWT 인터셉터)
                          │
                          ▼
                  [Backend REST API — `/api/...`]
```

**디렉토리 구조**

```
frontend/src/
├── main.tsx              ─ React entrypoint (createRoot + HashRouter)
├── app.tsx               ─ AuthProvider + Routes
├── constants.ts          ─ DEFAULT_AVATAR 등 공용 상수
├── api/                  ─ 백엔드 호출 함수 (axios 기반)
│   ├── client.ts         ─ axios 인스턴스 + JWT 헤더 인터셉터
│   ├── articles.ts       ─ Article CRUD + favorite
│   ├── auth.ts           ─ login/register/getCurrentUser/updateUser
│   ├── comments.ts       ─ list/add/delete
│   ├── profiles.ts       ─ get/follow/unfollow
│   └── tags.ts           ─ 태그 목록
├── hooks/
│   └── use-auth.ts       ─ AuthContext + useAuthProvider + getToken (localStorage 영속화)
├── components/           ─ 재사용 가능한 UI 조각
│   ├── header.tsx        ─ 상단 네비게이션
│   ├── footer.tsx        ─ 하단 푸터
│   ├── article-preview.tsx ─ 글 카드 (목록 화면용)
│   ├── favorite-button.tsx ─ 옵티미스틱 토글 버튼
│   ├── pagination.tsx    ─ 페이지네이션
│   └── state/            ─ Loading/Error/Empty 3종 상태 컴포넌트
│       ├── empty-state.tsx
│       ├── error-state.tsx
│       └── loading-state.tsx
├── pages/                ─ Routes의 화면 단위
│   ├── home-page.tsx
│   ├── login-page.tsx
│   ├── register-page.tsx
│   ├── settings-page.tsx
│   ├── editor-page.tsx
│   ├── article-page.tsx  ─ 본문 + CommentSection + CommentCard 내포
│   └── profile-page.tsx
├── styles/
│   └── global.css        ─ Bootstrap 기반 글로벌 스타일 (디자인 토큰 포함)
├── types/
│   └── css-modules.d.ts  ─ *.module.css 타입 선언
└── utils/
    ├── date.ts           ─ formatArticleDate
    └── errors.ts         ─ parseApiErrors (axios 에러 → string[])
```

**📖 읽기 순서 가이드**

> 이 프로젝트를 처음 읽는다면 아래 순서를 추천합니다.

1. **`main.tsx`** → React 엔트리포인트. HashRouter로 시작한다.
2. **`app.tsx`** → 라우팅 테이블 + AuthProvider. 어떤 URL에 어떤 Page가 매핑되는지 파악.
3. **`hooks/use-auth.ts`** → Context API + localStorage로 사용자 세션을 영속화. 다른 곳에서 `useAuth()`로 사용된다.
4. **`api/client.ts`** → axios 인스턴스 + JWT 인터셉터. 모든 API 호출의 공통 진입점.
5. **`api/articles.ts`** → 가장 큰 도메인(Article)의 모든 엔드포인트.
6. **`pages/home-page.tsx`** → Global/Your/Tag 3가지 피드 + 페이지네이션이 모두 들어 있어 데이터 흐름의 전형을 보여준다.
7. **`pages/article-page.tsx`** → 본문 + CommentSection까지 포함. SPA에서 한 화면이 어떻게 여러 책임을 가지는지 학습.
8. **`components/state/`** → Loading/Error/Empty 패턴이 모든 페이지에서 동일하게 쓰임. 한 번만 익히면 모든 페이지에 적용 가능.

**기술 선택**

| 기술 | 선택 이유 |
|------|-----------|
| React 19 + TypeScript | board-playground 표준 (`devtoolkit.config.yaml`) — 타입 안전성 + 컴포넌트 모델 |
| Vite | dev 서버 부팅 빠름 + ES module native bundling |
| HashRouter (react-router-dom) | 정적 호스팅에서도 동작하도록 `#/route` 사용. 백엔드 라우팅 충돌 회피. |
| Context API + localStorage (use-auth.ts) | 외부 store(Redux/Zustand) 없이 인증 상태만 단순 영속화. 학습용 코드에 적합. |
| axios + interceptor | fetch 대비 인터셉터/에러 형태가 일관적 — JWT 헤더 부착이 한 곳에서 처리. |
| CSS Modules (`*.module.css`) | 컴포넌트 단위 스타일 격리. ADR-0038 §8 styling solution 충족. |
| marked | Article body의 Markdown → HTML 렌더 (article-page.tsx에서 사용). |

**📝 용어 사전 (Glossary)**

| 용어 | 설명 |
|------|------|
| Conduit | RealWorld 스펙의 가상 매체 이름. 본 프로젝트의 도메인 이름. |
| Article | 사용자가 작성하는 글. slug로 식별 (예: `how-to-train-your-dragon-1`). |
| Feed | Article 목록. "Your"(팔로우한 사람의 글) / "Global"(모두) / "Tag"(특정 태그) 3종. |
| Favorite | 좋아요. 한 사용자가 한 글에 1번만 토글 가능. |
| Profile | 사용자 공개 정보 (username, bio, image, following). |
| Token (JWT) | 로그인 시 발급되는 인증 토큰. localStorage(`conduit_token`)에 저장. |
| Optimistic Update | 서버 응답 전 UI를 미리 갱신하고 실패 시 롤백하는 패턴. favorite-button.tsx에서 사용. |

**⚙️ 환경/설정 개요**

| 항목 | 값 / 설명 |
|------|-----------|
| Node | 22 LTS 권장 (`frontend/package.json` engines) |
| 패키지 매니저 | pnpm 10 (workspace) |
| 빌드 도구 | Vite (dev 서버 + 프로덕션 번들) |
| 환경변수 | `VITE_API_URL` — 백엔드 base URL (기본 `/api`) |
| 라우팅 | HashRouter (`#/...`) — 정적 호스팅 호환 |
| 상태 영속화 | localStorage 키 `conduit_token`, `conduit_user` |
| 빌드 명령 | `pnpm tsc --noEmit && pnpm build` |
| 개발 서버 | `pnpm dev` → 기본 5173 포트 |
| 테스트 | Vitest (단위) + Playwright (e2e, `frontend/e2e/`) |

**📚 주니어 선수 지식**

- React Hooks: `useState`, `useEffect`, `useContext`, `useMemo`, `useCallback`
- React Router (v6+): `Routes/Route`, `Link/NavLink`, `useNavigate`, `useParams`, `useLocation`
- TypeScript: `interface`, generic, optional chaining, type guard
- HTTP/REST + JWT bearer 토큰
- CSS Modules — 클래스 이름이 빌드 시 hash-suffix 처리되어 글로벌 충돌 없이 격리됨
- Optimistic UI 패턴 (실패 시 롤백)

---

> 이 문서는 LLM(Claude)이 자동 생성한 학습 자료입니다. 사실 확인은 원본 소스 파일을 우선 신뢰해주세요. 재실행 시 갱신됩니다.
