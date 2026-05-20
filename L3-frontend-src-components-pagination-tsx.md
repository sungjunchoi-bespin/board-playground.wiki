# 🔬 frontend/src/components/pagination.tsx

## 🔬 frontend/src/components/pagination.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/pagination.tsx`
> 리뷰 기준: #6 설계, #9 네이밍, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 페이지 번호 버튼들. 부모가 currentPage 상태를 들고, 본 컴포넌트는 표시 + 클릭 콜백만 담당하는 **controlled component**.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 글 목록 화면(HomePage, ProfilePage)의 페이지 전환 UI.
**L2 패키지에서**: `components/` 의 controlled UI.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/home-page.tsx` | render | 글 목록 하단 |
| `pages/profile-page.tsx` | render | 동일 |

---

### 0. import + props 타입

```typescript
import styles from "./pagination.module.css";

interface PaginationProps {
  totalPages: number;
  currentPage: number;
  onPageChange: (page: number) => void;
  label?: string;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | CSS Module만 import | 외부 의존 0 — 순수 UI |
| 3~8 | 4개 props (label만 optional) | totalPages + currentPage + 핸들러 + a11y label |
| 7 | `label = "Article pages"` default | aria-label 기본값 |

---

### 1. `Pagination({...})`

```typescript
export default function Pagination({
  totalPages, currentPage, onPageChange, label = "Article pages",
}: PaginationProps) {
  if (totalPages <= 1) return null;

  const pages = Array.from({ length: totalPages }, (_, i) => i + 1);

  return (
    <nav aria-label={label}>
      <ul className={styles.pagination}>
        {pages.map((page) => {
          const isActive = page === currentPage;
          return (
            <li key={page}
                className={`${styles.pageItem} ${isActive ? styles.pageItemActive : ""}`}>
              <button
                className={styles.pageLink}
                onClick={() => onPageChange(page)}
                aria-current={isActive ? "page" : undefined}
                aria-label={`Go to page ${page}`}
              >
                {page}
              </button>
            </li>
          );
        })}
      </ul>
    </nav>
  );
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 4 | `if (totalPages <= 1) return null` | 1 페이지면 렌더 안 함 | 페이지 1개일 때 페이지네이션은 노이즈 | #6 |
| 6 | `Array.from({ length: N }, (_, i) => i + 1)` | 1..N 배열 생성 | for문 대신 함수형 | #14 |
| 8 | `<nav aria-label={label}>` | a11y 랜드마크 | 스크린 리더가 "페이지네이션 영역" 인식 | #14 |
| 13 | `key={page}` | 페이지 번호가 자연 unique | array index 사용 안 함 (그것도 사실 같은 값이지만 의도 명확) | #14 |
| 14 | template literal로 className 조립 | active 분기 | clsx 같은 라이브러리 미사용 — 작은 케이스라 그냥 처리 | #14 |
| 17 | `onClick={() => onPageChange(page)}` | 클로저 — 클릭한 페이지 번호 캡쳐 | 부모가 setCurrentPage(page) 호출 | #6 |
| 18 | `aria-current={isActive ? "page" : undefined}` | 현재 페이지 명시 | 스크린 리더가 "current page" 안내 | #14 |
| 19 | `aria-label={\`Go to page ${page}\`}` | 버튼 텍스트 보강 | 시각적으론 숫자만 보이지만 a11y는 풀 문장 | #14 |

---

### 💡 주니어 팁

- **Controlled component 패턴**: 컴포넌트가 자기 상태를 안 들고, 부모에서 받음. 같은 상태가 여러 곳에 필요하거나 (예: URL 동기화) 다중 페이지네이션이 필요할 때 유리.
- **`undefined`로 aria 속성 제거**: React는 `undefined` props는 DOM에 안 붙임. `aria-current={undefined}` → 속성 자체가 없는 상태. 빈 문자열 `""`은 다른 의미 — 주의.
- **totalPages가 0~1일 때 렌더 안 하는 게 깔끔**: 페이지 1개 = 페이지네이션 의미 없음. early return으로 트리에서 제거.

### ❌ 흔한 실수

- `<li>` 안에 `<a href="#">`를 쓰는 경우가 흔한데, 실제 페이지 이동이 아니라면 `<button>`이 정답. href="#"은 클릭 시 URL이 바뀌어 라우터 혼란 야기.
