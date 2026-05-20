# 🔬 frontend/src/utils/errors.ts

## 🔬 frontend/src/utils/errors.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/utils/errors.ts`
> 리뷰 기준: #9 네이밍, #10 오류 처리, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: axios 에러를 사람이 읽을 수 있는 메시지 배열로 변환. UI의 `<ErrorState>`에 그대로 넘길 수 있는 형태.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 모든 form Page의 catch 블록이 이 함수 1개에 수렴.
**L2 패키지에서**: `utils/` 디렉토리, 에러 처리 담당.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/login-page.tsx` 등 | 호출 | 로그인 실패 메시지 표시 |
| `components/state/error-state.tsx` | 결과 소비 | `string[]`을 받아 `<li>`로 렌더 |

---

### 0. import

```typescript
import axios from "axios";
```

axios에서 type guard 함수 `isAxiosError`를 가져오기 위해 import.

---

### 1. `parseApiErrors(err: unknown): string[]`

```typescript
export function parseApiErrors(err: unknown): string[] {
  if (axios.isAxiosError(err) && err.response?.data?.errors) {
    const errorObj = err.response.data.errors as Record<string, string[]>;
    return Object.entries(errorObj).flatMap(([field, messages]) =>
      messages.map((msg) => `${field} ${msg}`),
    );
  }
  if (err instanceof Error) {
    return [err.message];
  }
  return ["An unexpected error occurred"];
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `(err: unknown)` | TypeScript 4.4+에서 catch 변수의 안전한 타입 | `any`보다 안전 — 사용 전에 type guard 강제 | #10 |
| 2 | `axios.isAxiosError(err) && err.response?.data?.errors` | RealWorld API의 `{errors: {field: [...]}}` 형식인지 확인 | optional chaining으로 한 줄에 안전한 깊이 탐색 | #10 |
| 3 | `errorObj as Record<string, string[]>` | API 응답 구조 단언 | RealWorld 스펙 가정. 다른 API와 섞이면 위험할 수 있으니 백엔드와 한 페어. | #10 |
| 4~6 | `Object.entries(...).flatMap(([field, messages]) => messages.map(...))` | `{email: ["is invalid", "is taken"]}` → `["email is invalid", "email is taken"]` | flatMap으로 중첩 배열을 평탄화 | #14 |
| 8 | `if (err instanceof Error)` | 일반 Error 인스턴스라면 .message 사용 | 네트워크 오류, 코드 버그 등 | #10 |
| 11 | `return ["An unexpected error occurred"]` | 어떤 형태도 아니면 fallback 1개 | UI가 "에러 떴는데 메시지 없는" 상황을 만나지 않게 보장 | #10 |

---

### 💡 주니어 팁

- `unknown` 타입은 `any`보다 까다롭지만 안전하다. catch에서 받은 변수를 `e.message`로 바로 쓰면 TypeScript가 에러를 낸다. 위처럼 type guard로 좁혀가는 게 정석.
- "에러는 없으면 0건, 있으면 1건 이상"이 보장되도록 빈 배열을 반환하지 않는다. `errors.length === 0`을 "정상"이라는 의미로 쓸 수 있다.
- 백엔드와 합의한 응답 스키마(`{errors: {field: [...]}}`)에 의존하므로 백엔드가 형식을 바꾸면 같이 갱신해야 한다.
