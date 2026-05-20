# 🔬 frontend/src/app.tsx

## 🔬 frontend/src/app.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/app.tsx`
> 리뷰 기준: #4 PR 설명, #6 설계, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: AuthProvider로 트리를 감싸고 Header/Footer 사이에 Routes를 배치. URL → Page 매핑을 한 곳에서 본다.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 라우팅 + 인증 컨텍스트의 단일 진실 — 새 페이지가 추가되면 본 파일과 `pages/` 두 곳만 만지면 된다.
**L2 패키지에서**: `frontend/src` 루트.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `hooks/use-auth.ts` | use | `useAuthProvider()`로 Context value 생성 |
| `components/header.tsx` | render | 모든 페이지 위에 노출 |
| `components/footer.tsx` | render | 모든 페이지 아래에 노출 |
| `pages/*` | render | URL별 매핑 |

---

### 0. import 전체

```typescript
import { Routes, Route } from "react-router-dom";
import { useAuthProvider } from "@/hooks/use-auth";
import Header from "@/components/header";
import Footer from "@/components/footer";
import HomePage from "@/pages/home-page";
import LoginPage from "@/pages/login-page";
import RegisterPage from "@/pages/register-page";
import SettingsPage from "@/pages/settings-page";
import EditorPage from "@/pages/editor-page";
import ArticlePage from "@/pages/article-page";
import ProfilePage from "@/pages/profile-page";
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | Routes/Route | 외부 HashRouter 안에서만 동작 (main.tsx에서 감쌈) |
| 2 | useAuthProvider | Context value + Provider 컴포넌트 한 번에 반환 |
| 3~11 | 화면 컴포넌트 7개 | `@/` 절대 경로 — Vite alias |

---

### 1. `App()` 컴포넌트

```typescript
function App() {
  const { value, Provider } = useAuthProvider();

  return (
    <Provider value={value}>
      <Header />
      <main id="main-content" role="main">
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/login" element={<LoginPage />} />
          <Route path="/register" element={<RegisterPage />} />
          <Route path="/settings" element={<SettingsPage />} />
          <Route path="/editor" element={<EditorPage />} />
          <Route path="/editor/:slug" element={<EditorPage />} />
          <Route path="/article/:slug" element={<ArticlePage />} />
          <Route path="/profile/:username" element={<ProfilePage />} />
          <Route path="/profile/:username/favorites" element={<ProfilePage />} />
        </Routes>
      </main>
      <Footer />
    </Provider>
  );
}

export default App;
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `useAuthProvider()` | 한 번 호출 → 트리 전체에 컨텍스트 공유 | useAuthProvider는 useState 기반이라 매 렌더마다 새 value 객체. login/logout 콜백은 useCallback으로 memoize. | #6 |
| 4 | `<Provider value={value}>` | AuthContext.Provider 직접 사용 대신 useAuthProvider가 반환한 것을 사용 | 추상화로 hooks 파일이 모든 인증 로직 책임 | #6 |
| 6 | `<main id="main-content" role="main">` | a11y landmark | 스크린 리더가 "본문 건너뛰기" 가능. Skip-link 도입 시 target. | #14 |
| 7~17 | 9개 Route | URL → Page 매핑 | 같은 컴포넌트가 두 path를 처리하는 경우: editor (신규/편집), profile (my/favorites). 컴포넌트 안에서 `useParams`/`useLocation`으로 분기. | #6 |
| 19 | `<Footer />` | 모든 페이지 공통 | static. props 없음. | — |

---

### 💡 주니어 팁

- **편집/신규를 한 컴포넌트로**: `/editor`와 `/editor/:slug` 둘 다 EditorPage. slug 유무로 분기 — 코드 중복 회피.
- **favorites 탭도 한 컴포넌트로**: `/profile/:username`과 `/profile/:username/favorites` 둘 다 ProfilePage. `useLocation()`으로 현재 탭 판정.
- **`element={<XPage />}` vs `component={XPage}`**: react-router v6는 `element` 사용. v5의 `component` props는 deprecated.

### ❌ 흔한 실수

- `<Route path="*" element={<NotFound />} />` (catch-all)이 없다 — RealWorld 스펙 외 경로는 빈 본문이 노출됨. 후속 개선 항목.
