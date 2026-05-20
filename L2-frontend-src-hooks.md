# 📦 frontend/src/hooks

## 📦 frontend/src/hooks

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/hooks`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: React Context + 커스텀 훅 모음. 현재는 인증(`use-auth`) 1개만 존재하지만, 향후 다른 전역 상태도 같은 디렉토리에 추가될 예정.

**한 줄 요약**: 인증 상태(Context) + localStorage 영속화 + getToken helper를 한 파일에 묶은 useAuth 훅.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `use-auth.ts` | `AuthContext`, `useAuth()`, `useAuthProvider()`, `getToken()` 4개를 한 파일에 export |

**🔄 파일 간 호출 흐름**

```
app.tsx
  └─ useAuthProvider() → {value, Provider} 반환
       └─ <Provider value={value}>
            └─ Routes 하위 모든 컴포넌트
                 └─ useAuth() → {user, isAuthenticated, login, logout}

api/client.ts
  └─ getToken() → localStorage에서 토큰 직접 읽음 (Context 의존 없이 axios 인터셉터에서 호출 가능)
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Context + Provider | `AuthContext` + `useAuthProvider()` | 외부 라이브러리(Redux/Zustand) 없이 React 내장만으로 전역 상태 공유. 학습용 프로젝트 규모에 적합. |
| Lazy Initial State | `useState<User \| null>(() => { const stored = localStorage...; return JSON.parse(stored) })` | useState 초기값에 함수를 넘기면 첫 렌더에만 실행됨. localStorage 같은 비싼 동기 I/O를 매 렌더마다 반복하지 않음. |
| Side Effect Sync | `useEffect(() => { if (user) localStorage.setItem... else removeItem... }, [user])` | 상태가 바뀔 때마다 자동으로 localStorage에 반영. login/logout 코드에서 localStorage를 직접 만지지 않아도 됨. |
| Escape Hatch (getToken) | Context 밖에서도 호출 가능한 `getToken()` 별도 export | axios 인터셉터처럼 React 트리 밖에서 토큰이 필요할 때 사용. |

**의존 관계**

- 상위 사용처: `app.tsx`(useAuthProvider), 대부분의 `pages/*`·`components/*`(useAuth), `api/client.ts`(getToken)
- 사용하는 외부: React 내장 hooks
- 영속 저장소: localStorage 키 `conduit_token`, `conduit_user`
