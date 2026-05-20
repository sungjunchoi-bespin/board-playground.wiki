# 🔬 frontend/src/components/favorite-button.tsx

## 🔬 frontend/src/components/favorite-button.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/favorite-button.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #10 오류 처리, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: ♥ 토글 버튼. **Optimistic UI 패턴**의 전형 — 서버 응답 전에 UI를 즉시 갱신하고, 실패 시 롤백. 미로그인 상태면 `/login`으로 이동.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 사용자 인터랙션의 핵심 — 클릭 → API → 상태 갱신 → 시각 피드백.
**L2 패키지에서**: `components/` 의 액션 버튼.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `components/article-preview.tsx` | render (size="sm") | 카드 우측 ♥ |
| `pages/article-page.tsx` | render (size="lg") | 본문 상단의 큰 ♥ 버튼 |
| `api/articles.ts` | call | favoriteArticleApi / unfavoriteArticleApi |
| `hooks/use-auth.ts` | useAuth | isAuthenticated 확인 |

---

### 0. import + props 타입

```typescript
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
import { favoriteArticleApi, unfavoriteArticleApi } from "@/api/articles";
import styles from "./favorite-button.module.css";

interface FavoriteButtonProps {
  slug: string;
  favorited: boolean;
  favoritesCount: number;
  size?: "sm" | "lg";
  onToggled?: (favorited: boolean, count: number) => void;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 7~13 | props 5종 | slug/initial favorited/initial count + optional size + optional callback |
| 11 | `size?: "sm" \| "lg"` literal union | 두 가지 표현 (작은 카드용, 큰 본문용) |
| 12 | `onToggled?` | 부모가 결과 알고 싶을 때 (article-page가 article 상태 갱신용) |

---

### 1. `FavoriteButton({...})` — 본체

```typescript
export default function FavoriteButton({
  slug, favorited: initialFavorited, favoritesCount: initialCount,
  size = "sm", onToggled,
}: FavoriteButtonProps) {
  const { isAuthenticated } = useAuth();
  const navigate = useNavigate();
  const [favorited, setFavorited] = useState(initialFavorited);
  const [count, setCount] = useState(initialCount);
  const [loading, setLoading] = useState(false);
  // ... handleClick ...
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | props destructure with rename | `favorited: initialFavorited` — props 이름과 state 이름 충돌 회피 | initial로 받아 state로 옮김 (uncontrolled 패턴) | #14 |
| 4 | `size = "sm"` default | 작은 카드용이 더 흔함 | 명시적 기본값 | #14 |
| 6~7 | useAuth + useNavigate | 미인증 분기에 필요 | navigate는 콜백 안에서만 사용 | #6 |
| 8~10 | 3개의 useState | favorited/count/loading | 서버와 동기화 + 진행 중 표시 | #6 |

---

### 2. `handleClick()` — 핵심 로직 (Optimistic Update + Rollback)

```typescript
async function handleClick() {
  if (!isAuthenticated) { navigate("/login"); return; }
  if (loading) return;

  const prevFavorited = favorited;
  const prevCount = count;
  const newFavorited = !favorited;
  const newCount = newFavorited ? count + 1 : count - 1;

  setFavorited(newFavorited);
  setCount(newCount);
  setLoading(true);

  try {
    const article = newFavorited
      ? await favoriteArticleApi(slug)
      : await unfavoriteArticleApi(slug);
    setFavorited(article.favorited);
    setCount(article.favoritesCount);
    onToggled?.(article.favorited, article.favoritesCount);
  } catch {
    setFavorited(prevFavorited);
    setCount(prevCount);
  } finally {
    setLoading(false);
  }
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | 미인증 시 `/login` 이동 | 클릭한 사용자가 로그인 안 함 | UX 친화 — 안 되는 이유를 액션으로 안내 | #7 |
| 3 | `if (loading) return` | 더블 클릭 방지 | 진행 중이면 무시 | #10 |
| 5~6 | prev 값 백업 | 롤백 대비 | 클로저로 catch까지 살아남음 | #10 |
| 7~8 | 다음 상태 계산 | favorited 토글, count ±1 | 서버에 가기 전에 미리 계산 | #6 |
| 10~12 | **Optimistic UI**: 응답 전 UI 갱신 | 사용자가 즉시 피드백 받음 | 네트워크 지연을 사용자에게 숨김 | #7 |
| 15~17 | API 호출 | favorited 방향에 따라 다른 endpoint | api/articles.ts의 두 함수 | #6 |
| 18~20 | 서버 응답으로 다시 동기 | 정확한 값으로 덮어쓰기 | 다른 사용자가 동시에 ♥ 한 경우도 반영 | #7 |
| 20 | `onToggled?.(...)` | 부모가 알고 싶다면 콜백 | optional chaining — 없어도 OK | #10 |
| 21~24 | **catch에서 롤백** | 서버 실패 시 이전 상태 복원 | optimistic의 핵심 — 실패해도 일관성 유지 | #10 |
| 25~27 | finally setLoading(false) | 성공/실패 무관하게 항상 | UX — 진행 중 표시 해제 | #10 |

---

### 3. className 결정 + JSX

```typescript
let className: string;
if (size === "lg") {
  className = favorited ? styles.favoriteBtnLgActive : styles.favoriteBtnLg;
} else {
  className = favorited ? styles.favoriteBtnActive : styles.favoriteBtn;
}

const actionLabel = favorited
  ? `Unfavorite article (${count} favorites)`
  : `Favorite article (${count} favorites)`;

return (
  <button
    className={className}
    onClick={handleClick}
    disabled={loading}
    aria-pressed={favorited}
    aria-label={actionLabel}
    data-testid="favorite-button"
  >
    <span aria-hidden="true">{favorited ? "♥" : "♡"}</span>{" "}
    {size === "lg"
      ? `${favorited ? "Unfavorite" : "Favorite"} Article (${count})`
      : count}
  </button>
);
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1~6 | 4가지 className 분기 | size × favorited | 명시적 — switch 같은 미니 DSL이지만 직관적 | #14 |
| 8~10 | `actionLabel` | 스크린 리더용 안내 텍스트 | "♥" 자체는 의미를 못 읽으니 textual fallback | #14 |
| 14 | `aria-pressed={favorited}` | 토글 버튼임을 알림 | 스크린 리더가 "눌림/안 눌림" 안내 | #14 |
| 15 | `aria-label={actionLabel}` | 버튼 텍스트 대신 사용 | 시각적으로는 ♥와 숫자만 보이지만 a11y는 명확 | #14 |
| 16 | `data-testid` | Playwright e2e selector | DOM 변경에 안정적인 hook | #12 |
| 17 | `<span aria-hidden="true">` | ♥는 장식, 스크린 리더 무시 | actionLabel이 의미 전달 | #14 |

---

### 💡 주니어 팁

- **Optimistic Update의 4단**: ① prev 백업 → ② UI 즉시 갱신 → ③ try/await/catch에서 서버 응답 또는 롤백 → ④ finally에서 cleanup.
- **buttons should disable while loading**: 사용자 더블 클릭 + 중복 요청 방지. `disabled={loading}` 한 줄로 처리.
- **size prop은 진짜 다른 동작이 아닐 때만**: 본 컴포넌트는 size에 따라 className만 다름. 만약 동작이 달랐다면 별도 컴포넌트로 분리하는 게 나음.

### 🔒 보안·오류 처리

- catch에서 에러 자체를 무시하는 게 의도된 동작 — 사용자가 한 번 더 클릭하면 됨. 상세 에러를 표시하지 않음.
- 미인증 사용자가 로그인 페이지로 자동 이동 — UX 흐름 유지.

### ❌ 흔한 실수

- prev 값을 백업 안 하고 setFavorited(!favorited) 같이 쓰면, useState는 비동기라 다음 catch에서 정확한 이전 값을 못 가져옴. 명시적 변수에 담는 것이 안전.
