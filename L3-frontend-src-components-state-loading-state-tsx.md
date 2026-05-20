# 🔬 frontend/src/components/state/loading-state.tsx

## 🔬 frontend/src/components/state/loading-state.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/state/loading-state.tsx`
> 리뷰 기준: #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 로딩 중임을 표시하는 스피너 + 라벨. 3가지 크기 (sm/md/lg) 지원.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 비동기 데이터 fetching 동안 표시.
**L2 패키지에서**: `components/state/` 3종 중 loading.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/*` 대부분 | render | 로딩 중 표시 |
| `state.module.css` | style | spinner 애니메이션 |

---

### 0. import + props 타입

```typescript
import styles from "./state.module.css";

interface LoadingStateProps {
  label?: string;
  size?: "sm" | "md" | "lg";
}
```

---

### 1. `LoadingState({ label, size })`

```typescript
export default function LoadingState({
  label = "Loading...", size = "md",
}: LoadingStateProps) {
  return (
    <div
      className={`${styles.loading} ${styles[`loading_${size}`]}`}
      role="status"
      aria-live="polite"
      data-testid="loading-state"
    >
      <span className={styles.spinner} aria-hidden="true" />
      <span className={styles.loadingLabel}>{label}</span>
    </div>
  );
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | 두 props 모두 default | 호출자가 아무것도 안 줘도 동작 | sensible defaults | #14 |
| 6 | `styles[\`loading_${size}\`]` 동적 클래스 접근 | 3개 변형을 한 줄로 | bracket notation으로 동적 키 | #14 |
| 7 | `role="status"` | a11y — 상태 표시 | error의 alert와 다름 — status는 덜 침입적 | #14 |
| 8 | `aria-live="polite"` | 즉시가 아닌 폴라이트 안내 | 사용자가 다른 일 끝나고 들음 — UX 친화 | #14 |
| 11 | `aria-hidden="true"` (spinner) | 시각만 의미 | label이 의미 전달 | #14 |

---

### 💡 주니어 팁

- **`aria-live="polite"` vs `role="alert"`**: alert는 무조건 즉시 announcement (urgent), polite는 사용자가 한 작업이 끝나면 (non-urgent). 로딩은 polite, 에러는 alert가 적절.
- **bracket notation으로 동적 클래스 접근**: `styles[\`loading_${size}\`]` — Vite/CSS Modules가 모든 가능한 키를 미리 만들어두면 동작. 만약 빌드 시 tree-shake로 안 만들어지는 변형이 있다면 못 찾을 수 있음 (이 프로젝트는 안전).
