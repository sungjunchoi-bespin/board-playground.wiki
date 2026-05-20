# 🔬 frontend/src/pages/login-page.tsx

## 🔬 frontend/src/pages/login-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/login-page.tsx`
> 리뷰 기준: #7 기능성, #10 오류 처리, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 이메일/비밀번호 로그인 폼. 성공 시 useAuth.login + `/`로 이동, 실패 시 ErrorState로 메시지 표시.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/login` 경로. 비인증 사용자의 진입점 중 하나.
**L2 패키지에서**: `pages/` 의 form 페이지 4종 중 하나.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/auth.ts` | call | loginApi |
| `hooks/use-auth.ts` | use | login() |
| `utils/errors.ts` | call | parseApiErrors |
| `components/state/error-state.tsx` | render | 실패 메시지 |

---

### 0. import + 컴포넌트 본체

```typescript
import { useState, FormEvent } from "react";
import { Link, useNavigate } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
import { loginApi } from "@/api/auth";
import { parseApiErrors } from "@/utils/errors";
import ErrorState from "@/components/state/error-state";
import styles from "./auth-page.module.css";

function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [errors, setErrors] = useState<string[]>([]);
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();
  // ... handleSubmit + render
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | FormEvent 타입 | submit 핸들러 시그니처 명확 |
| 9~14 | 4개 useState | 입력 2 + errors + loading |
| 15 | `auth-page.module.css` | login과 register가 공유 (스타일 통일) |

---

### 1. `handleSubmit(e)`

```typescript
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  setErrors([]);
  setLoading(true);

  try {
    const user = await loginApi(email, password);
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
| 2 | `e.preventDefault()` | 기본 form 제출(페이지 reload) 차단 | SPA에서 필수 | #7 |
| 3 | `setErrors([])` | 새 시도 전에 이전 에러 클리어 | UX — 사용자가 헷갈리지 않음 | #10 |
| 4 | `setLoading(true)` | 버튼 disable 트리거 | 더블 제출 방지 | #10 |
| 6~9 | API 호출 + 성공 분기 | login(user) → navigate("/") | localStorage 동기화는 useAuth 내부에서 자동 | #7 |
| 10~11 | catch → parseApiErrors | UI에 표시 가능한 형태로 변환 | utils/errors.ts 책임 위임 | #10 |
| 13 | finally setLoading(false) | 성공/실패 무관 cleanup | UX | #10 |

---

### 2. JSX 렌더

```typescript
return (
  <div className="auth-page">
    <div className="container page">
      <div className="row">
        <div className="col-md-6 offset-md-3 col-xs-12">
          <h1 className="text-xs-center">Sign in</h1>
          <p className="text-xs-center">
            <Link to="/register">Need an account?</Link>
          </p>

          <ErrorState errors={errors} />

          <form onSubmit={handleSubmit}>
            <fieldset disabled={loading}>
              <fieldset className="form-group">
                <input type="email" placeholder="Email"
                       value={email} onChange={(e) => setEmail(e.target.value)} required />
              </fieldset>
              <fieldset className="form-group">
                <input type="password" placeholder="Password"
                       value={password} onChange={(e) => setPassword(e.target.value)} required />
              </fieldset>
              <button type="submit" className={`btn btn-lg btn-primary pull-xs-right ${styles.submitBtn}`}>
                Sign in
              </button>
            </fieldset>
          </form>
        </div>
      </div>
    </div>
  </div>
);
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 7 | `<Link to="/register">` | 회원가입 페이지로 안내 | SPA navigation — full reload 안 함 | #7 |
| 10 | `<ErrorState errors={errors} />` | 에러 박스 (빈 배열이면 자동 hidden) | early return으로 깔끔 | #10 |
| 13 | `<fieldset disabled={loading}>` | 로딩 중 모든 입력/버튼 비활성 | 더블 제출 방지의 가장 간단한 방법 | #10 |
| 15~16 | `type="email"` HTML5 검증 | 형식 자동 체크 | 브라우저가 invalid면 form 제출 차단 | #14 |
| 17 | `required` | 빈 값 제출 방지 | 클라이언트 사이드 1차 검증 | #14 |

---

### 💡 주니어 팁

- **`<fieldset disabled={loading}>`로 모든 입력 비활성화**: 개별 input에 disabled를 각각 다 붙일 필요 없음. HTML5 표준.
- **`type="email"` + `required`**: 백엔드 호출 전에 클라이언트에서 1차 검증. 사용자가 빈 이메일로 제출 시도하면 브라우저가 "이메일을 입력하세요" 자동 안내.
- **navigate 후 컴포넌트 unmount**: 성공 분기 후 navigate("/")로 이동하면 LoginPage가 사라짐. setLoading(false)가 finally에서 호출되지만 unmount된 컴포넌트라 무시 — 안전.

### 🔒 보안

- 비밀번호는 평문 form value. HTTPS로 안전 전송. 클라이언트 hash 안 함 — RealWorld 표준.
- input value를 useState로 들고 있어 비밀번호가 메모리에 남음. 단순한 학습 코드. 프로덕션은 ref 기반이나 비밀번호 매니저 친화 코드 고려.
