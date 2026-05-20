# 🔬 frontend/src/components/state/error-state.tsx

## 🔬 frontend/src/components/state/error-state.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/state/error-state.tsx`
> 리뷰 기준: #10 오류 처리, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 에러 메시지 목록 표시 컴포넌트. `parseApiErrors`의 결과를 그대로 받음.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: form 페이지 상단에 위치 — 제출 실패 시 메시지 안내.
**L2 패키지에서**: `components/state/` 3종 중 error.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/login-page.tsx`, `register-page.tsx`, `settings-page.tsx`, `editor-page.tsx` | render | form 페이지마다 사용 |
| `utils/errors.ts` | data source | parseApiErrors 결과 |

---

### 0. import + props 타입

```typescript
import styles from "./state.module.css";

interface ErrorStateProps {
  errors: string[];
  title?: string;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 3~6 | errors required, title optional | 메시지 배열은 비어있어도 OK (early return) |

---

### 1. `ErrorState({ errors, title })`

```typescript
export default function ErrorState({ errors, title }: ErrorStateProps) {
  if (errors.length === 0) return null;
  return (
    <div className={styles.errorBox} role="alert" data-testid="error-state">
      {title && <p className={styles.errorTitle}>{title}</p>}
      <ul className={styles.errorList}>
        {errors.map((err, i) => (
          <li key={i}>{err}</li>
        ))}
      </ul>
    </div>
  );
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `if (errors.length === 0) return null` | 에러 없으면 DOM에 안 넣음 | 에러 없을 때 빈 박스가 보이는 일 방지 | #10 |
| 4 | `role="alert"` | a11y — 즉시 안내 | 스크린 리더가 새 메시지 등장을 자동 announcement | #14 |
| 5 | title 조건부 | 옵션 표기 | 호출자가 안 주면 그냥 메시지만 | #14 |
| 8 | `key={i}` (array index) | 에러 메시지는 정렬/필터 안 됨 | 일반적으로 index key는 피하지만, 본 케이스는 안전 | #14 |

---

### 💡 주니어 팁

- **role="alert"의 부작용 주의**: 스크린 리더가 메시지를 곧바로 읽음. 시각 사용자는 박스를 보고, 비시각 사용자는 즉시 들음. 잘못 쓰면 노이즈 — 정말 사용자가 알아야 할 에러에만.
- **빈 배열일 때 null 반환**: 깔끔. 부모에서 `errors.length > 0 && <ErrorState ...>` 같은 분기를 안 해도 됨.
