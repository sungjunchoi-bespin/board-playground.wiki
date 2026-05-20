# 🔬 frontend/src/components/state/empty-state.tsx

## 🔬 frontend/src/components/state/empty-state.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/state/empty-state.tsx`
> 리뷰 기준: #6 설계, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 데이터가 없을 때 표시할 안내 UI. 아이콘 + 제목 + 힌트 + (선택) 액션 슬롯.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 비동기 페이지의 4단(loading/error/empty/data) 중 empty 표시.
**L2 패키지에서**: `components/state/` 의 3종 중 하나.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/home-page.tsx`, `pages/profile-page.tsx`, `pages/article-page.tsx` | render | 글/댓글이 없을 때 |
| `state.module.css` | style | 3종이 공통 사용 |

---

### 0. import + props 타입

```typescript
import type { ReactNode } from "react";
import styles from "./state.module.css";

interface EmptyStateProps {
  icon?: string;
  title: string;
  hint?: string;
  action?: ReactNode;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | `import type { ReactNode }` | 임의 React 자식 받기 (Link, Button 등) |
| 4~9 | title만 required, 나머지 optional | 최소 정보 강제 |
| 8 | `action?: ReactNode` | slot 패턴 — 부모가 컴포넌트를 통째로 넘김 |

---

### 1. `EmptyState({...})`

```typescript
export default function EmptyState({
  icon = "📭", title, hint, action,
}: EmptyStateProps) {
  return (
    <div className={styles.empty} data-testid="empty-state">
      <div className={styles.emptyIcon} aria-hidden="true">
        {icon}
      </div>
      <p className={styles.emptyTitle}>{title}</p>
      {hint && <p className={styles.emptyHint}>{hint}</p>}
      {action && <div className={styles.emptyAction}>{action}</div>}
    </div>
  );
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `icon = "📭"` default | 메일박스 빈 이모지 | 어울리는 기본값 — 호출자가 안 넘기면 fallback | #14 |
| 5 | `data-testid="empty-state"` | Playwright selector | e2e 테스트 안정성 | #14 |
| 6 | `aria-hidden="true"` | 아이콘은 장식 | 스크린 리더 무시 — title이 의미 전달 | #14 |
| 10~11 | 조건부 렌더 | 빈 props는 DOM에서 제거 | 노이즈 회피 | #6 |

---

### 💡 주니어 팁

- **Slot 패턴**: `action` props에 `<Link to="/">Write your first article</Link>` 같은 컴포넌트를 통째로 넘김. 자식 컴포넌트가 어떤 UI를 렌더할지 모르지만 자리는 마련. 유연한 컴포넌트 만들 때 자주 쓰임.
- **emoji vs 아이콘 컴포넌트**: emoji는 폰트 의존 + 시각 일관성 떨어짐. 본 프로젝트는 학습용이라 OK. 프로덕션은 SVG 아이콘 라이브러리(lucide, heroicons 등) 권장.
