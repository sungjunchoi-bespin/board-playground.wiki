# 🔬 frontend/src/pages/register-page.tsx

## 🔬 frontend/src/pages/register-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/register-page.tsx`
> 리뷰 기준: #7 기능성, #10 오류 처리, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: username/email/password 회원가입 폼. 성공 시 자동 로그인 + `/`로 이동. **LoginPage와 패턴이 거의 동일**.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/register` 경로. 비인증 사용자의 진입점 중 하나.
**L2 패키지에서**: `pages/` 의 form 페이지 4종 중 하나.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/login-page.tsx` | sibling | 거의 동일 구조, username 필드만 추가 |
| `api/auth.ts` | call | registerApi |
| `hooks/use-auth.ts` | use | login() (회원가입 직후 자동 로그인) |
| `utils/errors.ts` | call | parseApiErrors |

---

### 0. import + state

```typescript
import { useState, FormEvent } from "react";
import { Link, useNavigate } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
import { registerApi } from "@/api/auth";
import { parseApiErrors } from "@/utils/errors";
import ErrorState from "@/components/state/error-state";
import styles from "./auth-page.module.css";

function RegisterPage() {
  const [username, setUsername] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [errors, setErrors] = useState<string[]>([]);
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();
  ...
}
```

LoginPage 대비 username 입력 1개 추가. 나머지 동일.

---

### 1. `handleSubmit(e)`

```typescript
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  setErrors([]);
  setLoading(true);

  try {
    const user = await registerApi(username, email, password);
    login(user);
    navigate("/");
  } catch (err) {
    setErrors(parseApiErrors(err));
  } finally {
    setLoading(false);
  }
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 6~9 | `registerApi(username, email, password)` | 회원가입 + 응답 user 받음 | 응답으로 받은 user에는 token이 채워져 있음 | #7 |
| 8 | `login(user)` | 회원가입 직후 자동 로그인 | 사용자가 다시 로그인할 필요 없음 — UX | #7 |
| 9 | `navigate("/")` | 홈으로 이동 | LoginPage와 동일 흐름 | #7 |

---

### 2. JSX 렌더 (LoginPage와 차이만 표시)

```typescript
<input type="text" placeholder="Username" value={username}
       onChange={(e) => setUsername(e.target.value)} required />
<input type="email" placeholder="Email" ... />
<input type="password" placeholder="Password" ...
       required minLength={8} />
<button type="submit">Sign up</button>
```

**설명**

| 차이점 | 의도 | 설명 | 리뷰 기준 |
|--------|------|------|----------|
| Username input 추가 (type="text") | 회원가입 식별자 | username은 RealWorld API에서 unique 식별자 (URL slug 역할) | #7 |
| Password `minLength={8}` | 클라이언트 검증 강화 | LoginPage는 minLength 없음 (기존 비밀번호일 수 있음). RegisterPage는 신규라 강제. | #11 |
| `<Link to="/login">Have an account?</Link>` | 상호 안내 | 회원가입 페이지에서도 로그인 페이지로 이동 가능 | #7 |

---

### 💡 주니어 팁

- **LoginPage와 RegisterPage의 코드 중복**: 굳이 추상화 안 함. 학습용 코드에서 두 페이지는 의도/동작이 다르므로 분리 유지가 가독성에 좋음. 추상화는 3번째 비슷한 페이지가 생길 때 고려.
- **자동 로그인 패턴**: 회원가입 응답이 token까지 포함하므로 별도 login 호출 없이 응답 user를 그대로 Context에 넣음. 사용자는 회원가입 → 즉시 홈.
- **`minLength={8}`은 클라이언트 검증**: 백엔드도 같은 정책으로 검증해야 함. 클라이언트만 신뢰하면 API 직접 호출로 우회 가능.

### 🔒 보안

- LoginPage 동일 — 비밀번호 평문 전송, HTTPS 의존.
- `minLength={8}` 같은 검증은 UX 개선용. 실제 보안은 백엔드.
