# 🔬 frontend/src/api/client.ts

## 🔬 frontend/src/api/client.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/client.ts`
> 리뷰 기준: #6 설계, #10 오류 처리, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 모든 API 호출이 공유하는 axios 인스턴스. baseURL 설정 + 매 요청마다 JWT 토큰을 Authorization 헤더에 자동 부착하는 인터셉터 포함.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 백엔드와 통신하는 **단일 통로**. 모든 도메인 모듈(`articles.ts`, `auth.ts` 등)이 이 인스턴스를 import해서 사용.
**L2 패키지에서**: `api/` 의 공통 인프라.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/articles.ts`, `api/auth.ts`, `api/comments.ts`, `api/profiles.ts`, `api/tags.ts` | import | apiClient를 가져다 씀 |
| `hooks/use-auth.ts` | import | `getToken()`을 호출해 토큰 조회 |

---

### 0. import + 모듈 본문

```typescript
import axios from "axios";
import { getToken } from "@/hooks/use-auth";

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "/api",
  headers: {
    "Content-Type": "application/json",
  },
});
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `import axios` | HTTP 클라이언트 | fetch보다 인터셉터/에러 형태가 일관적 | #6 |
| 2 | `import { getToken } from "@/hooks/use-auth"` | Context 밖에서 localStorage 토큰 접근 | use-auth는 escape hatch로 getToken만 별도 export | #6 |
| 4~9 | `axios.create({ baseURL, headers })` | 인스턴스 하나 생성 후 공유 | global axios가 아닌 named instance — 다른 외부 API 호출과 격리 | #6 |
| 5 | `baseURL: import.meta.env.VITE_API_URL \|\| "/api"` | 환경변수 우선, 없으면 `/api`로 같은 도메인 호출 | Vite는 `VITE_` prefix만 클라이언트에 노출. 보안상 안전. | #11 |

---

### 1. Request Interceptor

```typescript
apiClient.interceptors.request.use((config) => {
  const token = getToken();
  if (token) {
    config.headers.Authorization = `Token ${token}`;
  }
  return config;
});
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `interceptors.request.use(callback)` | 매 요청 직전에 callback 실행 | axios의 미들웨어 패턴 | #6 |
| 2 | `const token = getToken()` | localStorage에서 직접 읽기 | Context 의존 없이 React 트리 밖에서도 작동 | #6 |
| 3~5 | `if (token) { config.headers.Authorization = \`Token ${token}\` }` | 토큰이 있을 때만 헤더 부착 | 비로그인 요청(`/users/login` 등)에는 헤더 없이 호출 — 백엔드가 거부하지 않음 | #11 |
| — | `\`Token ${token}\`` (Bearer가 아님!) | RealWorld 스펙은 `Token` prefix 사용 | 일반적인 `Bearer ${token}`이 아님에 주의. 백엔드 합의에 맞춤. | #11 |

---

### 2. default export

```typescript
export default apiClient;
```

**설명**

| 줄 | 코드 | 의도 | 설명 |
|----|------|------|------|
| 1 | `export default apiClient` | 도메인 파일들이 `import apiClient from "./client"`로 가져옴 | default export 1개 — 한 모듈에 한 가지 진입점 |

---

### 💡 주니어 팁

- **인터셉터는 한 번만 등록**된다. 이 파일은 모듈 시스템 덕분에 앱 생명주기 동안 단 한 번 평가된다.
- 토큰 형식은 백엔드 합의에 따른다. 본 프로젝트는 RealWorld 스펙대로 `Token` prefix. 표준 OAuth `Bearer`와 다름.

### 🔒 보안·오류 처리

- `getToken()`은 localStorage를 읽는다. XSS 공격이 발생하면 토큰이 노출될 수 있다 — 본 프로젝트는 학습용이라 단순한 방식을 채택했지만, 프로덕션에서는 httpOnly 쿠키를 권장.
- `VITE_API_URL`은 클라이언트 번들에 포함되므로 시크릿이 아님. 백엔드 URL 자체는 공개 정보로 취급 가능.
