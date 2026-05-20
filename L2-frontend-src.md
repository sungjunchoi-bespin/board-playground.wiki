# 📦 frontend/src

## 📦 frontend/src (root)

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: 프로젝트 진입점. React 렌더 트리의 최상단을 정의한다.

**한 줄 요약**: `main.tsx`가 React를 부팅하고 `app.tsx`가 라우팅 + 인증 컨텍스트를 묶는다. 그 외 공용 상수는 `constants.ts`.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `main.tsx` | createRoot로 React 부팅, HashRouter로 라우터 컨텍스트 시작 |
| `app.tsx` | AuthProvider + Routes 정의, Header/Footer 배치 |
| `constants.ts` | DEFAULT_AVATAR 등 전역 상수 |

**🔄 파일 간 호출 흐름**

```
main.tsx
  └─ ReactDOM.createRoot → <StrictMode> → <HashRouter> → <App />
       └─ app.tsx
            └─ useAuthProvider() → <Provider value={...}>
                 ├─ <Header />
                 ├─ <Routes> → 각 Page 컴포넌트
                 └─ <Footer />
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Provider 패턴 | `app.tsx`의 `<Provider value={value}>` | 상위에서 Context를 한 번만 주입하면 하위 모든 컴포넌트가 `useAuth()`로 인증 상태 읽기/쓰기 가능. props drilling 회피. |
| Hash 라우팅 | `main.tsx`의 `<HashRouter>` | URL이 `https://site/#/path` 형태가 되어 서버 라우팅 설정 없이도 SPA가 동작. GitHub Pages 같은 정적 호스팅에서 유용. |
| StrictMode | `main.tsx` | 개발 모드에서 effect를 두 번 실행해 부작용 추적을 돕는 React 도구. 프로덕션에서는 무시됨. |

**의존 관계**

- 상위: 없음 (엔트리포인트)
- 사용하는 모듈: `@/hooks/use-auth`, `@/components/*`, `@/pages/*`, `@/styles/global.css`
