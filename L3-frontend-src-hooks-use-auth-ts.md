# 🔬 frontend/src/hooks/use-auth.ts

## 🔬 frontend/src/hooks/use-auth.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/hooks/use-auth.ts`
> 리뷰 기준: #6 설계, #8 복잡성, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: AuthContext + useAuth + useAuthProvider + getToken 4개를 한 파일에 묶어 인증 상태를 관리한다. localStorage에 토큰/사용자 영속화.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 인증 상태의 단일 진실. 모든 페이지의 로그인 여부 판정이 이 훅 1개에 수렴.
**L2 패키지에서**: `hooks/` 디렉토리 단독 파일.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `app.tsx` | useAuthProvider 호출 | 트리 최상위에서 1번만 |
| `components/header.tsx`, `pages/*` | useAuth 호출 | user/isAuthenticated 읽기, login/logout 호출 |
| `api/client.ts` | getToken 호출 | axios 인터셉터 |

---

### 0. import + 타입 + 상수

```typescript
import { createContext, useContext, useState, useEffect, useCallback } from "react";

export interface User {
  email: string; token: string; username: string;
  bio: string | null; image: string | null;
}

interface AuthContextType {
  user: User | null;
  isAuthenticated: boolean;
  login: (user: User) => void;
  logout: () => void;
}

const TOKEN_KEY = "conduit_token";
const USER_KEY = "conduit_user";
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | React 훅 5종 | 본 모듈은 Context API + state + effect 조합 |
| 3~6 | `User` export | api/auth.ts에서 타입만 import |
| 8~13 | Context 값의 모양 | user (null 가능), helper 2종 |
| 15~16 | localStorage 키 상수 | 한 곳에서 관리 — 키 충돌 회피 |

---

### 1. `AuthContext` (Context 객체)

```typescript
export const AuthContext = createContext<AuthContextType>({
  user: null,
  isAuthenticated: false,
  login: () => {},
  logout: () => {},
});
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | createContext에 기본값 | Provider 밖에서 useContext 호출돼도 type-safe |
| 2~5 | dummy 기본값 | login/logout이 no-op — 실수로 Provider 없이 쓰면 그냥 무동작 |

---

### 2. `useAuth(): AuthContextType` (소비자용 훅)

```typescript
export function useAuth(): AuthContextType {
  return useContext(AuthContext);
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | thin wrapper | useContext(AuthContext) 직접 호출보다 의도가 명확. 향후 추가 로직(예: throw if !provider) 들어가도 호출자 변경 불요. |

---

### 3. `useAuthProvider()` (제공자용 훅 — Provider 1번만 호출)

```typescript
export function useAuthProvider(): { value: AuthContextType; Provider: typeof AuthContext.Provider } {
  const [user, setUser] = useState<User | null>(() => {
    const stored = localStorage.getItem(USER_KEY);
    if (stored) {
      try { return JSON.parse(stored) as User; } catch { return null; }
    }
    return null;
  });

  useEffect(() => {
    if (user) {
      localStorage.setItem(TOKEN_KEY, user.token);
      localStorage.setItem(USER_KEY, JSON.stringify(user));
    } else {
      localStorage.removeItem(TOKEN_KEY);
      localStorage.removeItem(USER_KEY);
    }
  }, [user]);

  const login = useCallback((u: User) => setUser(u), []);
  const logout = useCallback(() => setUser(null), []);

  return {
    value: { user, isAuthenticated: user !== null, login, logout },
    Provider: AuthContext.Provider,
  };
}
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2~9 | `useState(() => {...})` lazy init | localStorage 읽기를 첫 렌더에만 | useState에 함수 넘기면 함수가 호출되어 초기값 반환. 매 렌더마다 localStorage 안 읽음. | #8 |
| 5~7 | try/catch | 손상된 JSON 방어 | localStorage가 외부에서 조작될 수 있음 — JSON.parse 실패해도 앱 정상 부팅 | #10 |
| 11~19 | `useEffect([user])` | 상태 ↔ localStorage 동기화 | user가 바뀔 때만 실행. login/logout 어느 쪽이든 localStorage 자동 정합. | #6 |
| 21~22 | `useCallback` | 콜백 identity 유지 | value 객체에 포함되는 함수가 매번 새 참조면 자식 컴포넌트 useEffect deps에서 무한 호출 위험 | #8 |
| 24~27 | value + Provider 반환 | 분리된 반환 | App.tsx가 `<Provider value={value}>` 형태로 사용 가능 | #6 |

---

### 4. `getToken(): string | null` (escape hatch)

```typescript
export function getToken(): string | null {
  return localStorage.getItem(TOKEN_KEY);
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | React 트리 밖에서도 호출 가능 | useState/useContext 안 씀 — 일반 함수. axios 인터셉터에서 사용. |
| 2 | localStorage 직접 접근 | Context 거치지 않음 — 의도된 escape hatch. |

---

### 💡 주니어 팁

- **provider 훅과 소비자 훅 분리**: useAuthProvider는 트리 1번, useAuth는 N번. 분리하지 않으면 자식 컴포넌트가 실수로 useState를 새로 만들어 트리 분기 발생.
- **lazy initial state**: `useState(localStorage.getItem(...))`처럼 함수 호출을 그대로 넘기면 매 렌더에 호출됨 (성능 손해). 화살표 함수로 감싸야 lazy.
- **useCallback의 의미**: 콜백을 의존 배열로 넘기는 곳이 있다면(예: 자식 useEffect deps), 매 렌더마다 새 참조면 무한 루프. value 객체의 함수가 그런 사례.

### 🔒 보안

- localStorage는 XSS에 취약. 외부 스크립트가 토큰을 읽을 수 있음. 학습용 단순화. 프로덕션은 httpOnly 쿠키 + SameSite 권장.
- 토큰 만료 시 자동 갱신 로직 없음 — RealWorld 백엔드가 long-lived JWT 사용. 만료되면 사용자가 다시 로그인.
