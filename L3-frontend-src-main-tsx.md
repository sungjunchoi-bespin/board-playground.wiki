# 🔬 frontend/src/main.tsx

## 🔬 frontend/src/main.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/main.tsx`
> 리뷰 기준: #6 설계, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: React 부팅 진입점. HTML의 `#root` 엘리먼트에 StrictMode + HashRouter로 감싼 App을 렌더.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 트리의 최상단. 이 파일이 평가되면서 앱이 시작됨.
**L2 패키지에서**: `frontend/src` 루트.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `app.tsx` | render | 라우팅 + Auth Provider |
| `styles/global.css` | side-effect import | 전역 스타일 적용 |
| `frontend/index.html` | DOM target | `<div id="root">` 요소 제공 |

---

### 0. import 전체

```typescript
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { HashRouter } from "react-router-dom";
import App from "./app";
import "./styles/global.css";
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | StrictMode | 개발 모드에서 effect 더블 호출로 부작용 탐지 |
| 2 | `createRoot` (React 18+ 신 API) | 구 `ReactDOM.render`는 deprecated |
| 3 | HashRouter | URL이 `#/path` 형태 — 정적 호스팅 호환 |
| 4 | App default import | 라우팅 트리 |
| 5 | side-effect CSS import | global.css가 빌드에 포함되도록 |

---

### 1. 렌더 호출 (top-level)

```typescript
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <HashRouter>
      <App />
    </HashRouter>
  </StrictMode>,
);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `document.getElementById("root")!` | non-null assertion (`!`) | `index.html`에 반드시 `<div id="root">`가 있다는 빌드 시점 약속. 없으면 런타임 에러로 빠르게 실패. | #14 |
| 1 | `createRoot(...).render(...)` | concurrent React 활성화 | React 18+의 신 API. Suspense/transitions 사용 가능. | #6 |
| 2 | `<StrictMode>` | 개발 도구 | 프로덕션에서는 자동 무시 — 런타임 오버헤드 없음. | #14 |
| 3 | `<HashRouter>` | 라우터 컨텍스트 시작 | App 내부에서 `useNavigate`, `Link` 등이 동작하려면 외부에 라우터가 있어야 함. | #6 |
| 4 | `<App />` | 실제 앱 트리 | app.tsx의 default export. | #6 |

---

### 💡 주니어 팁

- **글로벌 CSS는 main.tsx에서 import**: side-effect import. 컴포넌트별로 분산하면 로드 순서 보장 어려움. 본 프로젝트는 main.tsx가 유일한 진입점.
- **HashRouter vs BrowserRouter**: BrowserRouter는 서버가 모든 경로를 `index.html`로 매핑해야 함. HashRouter는 그럴 필요 없음 — 학습/데모용으로 더 편함.
- **StrictMode 부작용 더블 호출**: useEffect가 dev 모드에서 두 번 호출되는 것은 버그가 아님. 정리(cleanup)를 안 한 effect를 잡기 위함.

### ❌ 흔한 실수

- `!` (non-null assertion)를 남용하지 말 것. root element는 빌드 시점에 보장되므로 OK. 일반 코드에서는 type guard를 쓰는 것이 안전.
