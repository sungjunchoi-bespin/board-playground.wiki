# 🔬 frontend/src/api/auth.ts

## 🔬 frontend/src/api/auth.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/auth.ts`
> 리뷰 기준: #6 설계, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 로그인/회원가입/현재 사용자 조회/사용자 정보 수정 — 사용자 도메인의 4가지 endpoint.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 인증 흐름의 진입점. 응답으로 받은 `User`가 `useAuth().login(user)` 호출로 Context에 저장됨.
**L2 패키지에서**: `api/` 의 User/Auth 도메인.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/login-page.tsx` | 호출 | loginApi |
| `pages/register-page.tsx` | 호출 | registerApi |
| `pages/settings-page.tsx` | 호출 | updateUserApi |
| `hooks/use-auth.ts` | 타입 의존 | `User` 타입 import |

---

### 0. import + 타입

```typescript
import apiClient from "./client";
import type { User } from "@/hooks/use-auth";

interface AuthResponse {
  user: User;
}

export interface UpdateUserFields {
  email?: string; username?: string; password?: string;
  bio?: string; image?: string;
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 |
|----|------|------|------|
| 2 | `import type { User }` | 타입만 import (런타임 없음) | 순환 의존 회피 — User는 hooks에서 정의 |
| 4~6 | `AuthResponse` 내부 | `{user: User}` wrapper | 함수 내부에서만 사용 |
| 8~11 | `UpdateUserFields` export, 모든 필드 optional | 부분 업데이트 허용 | settings 페이지에서 입력된 필드만 보냄 |

---

### 1. `loginApi(email, password): Promise<User>`

```typescript
export async function loginApi(email: string, password: string): Promise<User> {
  const { data } = await apiClient.post<AuthResponse>("/users/login", {
    user: { email, password },
  });
  return data.user;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | 두 인자 모두 string, User 반환 | 성공 시 user.token이 채워져 있어 이후 인증 호출에 사용 |
| 2 | `POST /users/login`에 `{user: {...}}` 형식으로 요청 | RealWorld 스펙: 모든 body는 도메인 wrapper로 감싼다 |
| 4 | unwrap 후 User 반환 | 호출자는 wrapper 모름 |

---

### 2. `registerApi(username, email, password): Promise<User>`

```typescript
export async function registerApi(username: string, email: string, password: string): Promise<User> {
  const { data } = await apiClient.post<AuthResponse>("/users", {
    user: { username, email, password },
  });
  return data.user;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | 3개 필드 — username 추가 | login과 달리 username도 필요 |
| 2 | `POST /users` (collection root) | login은 `/users/login`이지만 register는 `/users` |

---

### 3. `getCurrentUserApi(): Promise<User>`

```typescript
export async function getCurrentUserApi(): Promise<User> {
  const { data } = await apiClient.get<AuthResponse>("/user");
  return data.user;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | `GET /user` (single) — Authorization 헤더로 식별 | client.ts 인터셉터가 토큰 자동 부착 |
| — | 현재는 직접 호출되는 곳이 없음 | 토큰 refresh 등 후속 기능 대비. 죽은 코드는 아님 — RealWorld 표준 API. |

---

### 4. `updateUserApi(fields): Promise<User>`

```typescript
export async function updateUserApi(fields: UpdateUserFields): Promise<User> {
  const { data } = await apiClient.put<AuthResponse>("/user", { user: fields });
  return data.user;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | partial fields (optional) | password가 빈 문자열이면 settings-page에서 제외하고 보냄 |
| 2 | `PUT /user` | 응답으로 token 갱신될 수도 있음 (백엔드 정책에 따라) |

---

### 💡 주니어 팁

- **wrapper 컨벤션 (`{user: {...}}`)**: RealWorld API 전용. 다른 API는 보통 root에 바로 객체. api/ 계층이 unwrap을 흡수하므로 UI 코드는 깔끔하게 유지.
- **`Promise<User>`만 반환**: 에러는 throw로 처리. 호출자(login-page.tsx)는 try/catch + parseApiErrors로 핸들링.

### 🔒 보안

- 비밀번호 평문이 HTTPS body로 전송됨 (RealWorld 표준). 클라이언트에서 hash하지 않는다. 백엔드 책임.
- 토큰은 응답으로만 받음 — 클라이언트가 생성하지 않음.
