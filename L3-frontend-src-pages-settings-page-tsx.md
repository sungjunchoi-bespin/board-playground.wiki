# 🔬 frontend/src/pages/settings-page.tsx

## 🔬 frontend/src/pages/settings-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/settings-page.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #10 오류 처리
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 프로필 편집 (image/username/bio/email/password) + 로그아웃 버튼. 현재 사용자 정보를 useAuth로 받아 form 초기값으로 사용.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/settings` 경로. 인증 사용자만 접근 (route guard는 아직 없음 — 후속 개선 항목).
**L2 패키지에서**: `pages/` 의 form 페이지 4종 중 하나.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/auth.ts` | call | updateUserApi |
| `hooks/use-auth.ts` | use | user, login, logout |
| `utils/errors.ts`, `components/state/error-state.tsx` | use | 에러 표시 |

---

### 0. import + state

```typescript
import { useState, useEffect, FormEvent } from "react";
import { useNavigate } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
import { updateUserApi } from "@/api/auth";
import { parseApiErrors } from "@/utils/errors";
import ErrorState from "@/components/state/error-state";
import styles from "./settings-page.module.css";

function SettingsPage() {
  const [image, setImage] = useState("");
  const [username, setUsername] = useState("");
  const [bio, setBio] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [errors, setErrors] = useState<string[]>([]);
  const [loading, setLoading] = useState(false);
  const { user, login, logout } = useAuth();
  const navigate = useNavigate();
  ...
}
```

5개 입력 필드 (password는 비어두면 변경 안 함) + errors + loading.

---

### 1. `useEffect([user])` — 폼 초기값 설정

```typescript
useEffect(() => {
  if (user) {
    setImage(user.image ?? "");
    setUsername(user.username);
    setBio(user.bio ?? "");
    setEmail(user.email);
  }
}, [user]);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `useEffect([user])` | user가 채워질 때 1회 + 변경 시 | localStorage에서 lazy init이지만 비동기 setState라 useEffect로 동기화 | #6 |
| 3 | `user.image ?? ""` nullish coalescing | null이면 빈 문자열 | input value는 string이어야 controlled 작동 | #14 |
| 4 | username/email은 항상 string | 안전 | API 응답 형태에 따라 다를 수 있음 | #6 |

---

### 2. `handleSubmit(e)`

```typescript
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  setErrors([]);
  setLoading(true);

  try {
    const fields: Record<string, string> = { email, username, bio, image };
    if (password) {
      fields.password = password;
    }
    const updated = await updateUserApi(fields);
    login(updated);
    navigate(`/profile/${updated.username}`);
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
| 6 | `Record<string, string>` | 동적 필드 모음 | TypeScript의 mapped type | #14 |
| 7~9 | password 분기 | 비어있으면 안 보냄 | 비번 변경 안 할 때 빈 string 보내면 백엔드가 빈 비번으로 설정할 위험 | #10 |
| 10 | `updateUserApi(fields)` | partial update | api/auth.ts의 UpdateUserFields와 매칭 | #7 |
| 11 | `login(updated)` | Context 갱신 | localStorage도 자동 (useAuth useEffect 덕분) | #6 |
| 12 | `navigate(\`/profile/${updated.username}\`)` | 프로필 페이지로 이동 | username 변경 가능 — 변경 후 새 URL로 | #7 |

---

### 3. `handleLogout()`

```typescript
function handleLogout() {
  logout();
  navigate("/");
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | `logout()` | Context 비움 + localStorage 제거 (useEffect 자동) |
| 3 | 홈으로 이동 | 비인증 상태에서 settings 페이지에 머무르면 빈 폼 보임 |

---

### 4. JSX 주요 부분

```typescript
<form onSubmit={handleSubmit}>
  <fieldset disabled={loading}>
    <input type="text" placeholder="URL of profile picture"
           value={image} onChange={(e) => setImage(e.target.value)} />
    <input type="text" placeholder="Username" value={username} required ... />
    <textarea rows={8} placeholder="Short bio about you" value={bio} ... />
    <input type="email" placeholder="Email" value={email} required ... />
    <input type="password" placeholder="New Password" value={password} ... />
    <button type="submit">Update Settings</button>
  </fieldset>
</form>

<hr />

<button type="button" className={`btn btn-outline-danger ${styles.logoutBtn}`}
        onClick={handleLogout}>
  Or click here to logout.
</button>
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 6 | `<textarea rows={8}>` | bio는 여러 줄 | textarea는 자동 controlled — value props 가능 | #14 |
| 9 | password 입력은 required 없음 | 변경 안 할 수 있음 | LoginPage/RegisterPage와 다름 | #14 |
| 13 | `<hr />` | 시각 구분선 | logout이 form 외부임을 명시 | #14 |
| 14 | `type="button"` | 명시적 — form submit 방지 | `<button>` 기본 type은 "submit"이라 button을 form 안에 두면 안 됨 | #14 |

---

### 💡 주니어 팁

- **partial update의 함정**: 빈 문자열을 그대로 보내면 백엔드가 "값을 빈 문자열로 설정" 의도로 해석할 수 있음. password 분기처럼 명시적으로 빠뜨려야 안전.
- **`?? ""`로 null → "" 변환**: controlled input의 value는 string이어야 함. null/undefined면 React가 uncontrolled로 전환되어 경고.
- **`type="button"` 명시는 form 안의 부수 버튼에 필수**: 기본 type=submit이라 logout 버튼도 submit으로 작동할 수 있음. 명시적으로 button으로 지정.

### ❌ 흔한 실수

- route guard 부재 — 비인증 사용자가 `/settings` 직접 URL로 접속하면 빈 폼이 표시됨. 후속 개선: `useEffect`에서 `if (!isAuthenticated) navigate("/login")`.
