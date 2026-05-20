# 🔬 frontend/src/utils/date.ts

## 🔬 frontend/src/utils/date.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/utils/date.ts`
> 리뷰 기준: #9 네이밍, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: ISO 날짜 문자열을 "May 20, 2026" 같은 영문 형식으로 변환하는 순수 함수.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 도메인 무관 헬퍼. 어디서든 import 가능.
**L2 패키지에서**: `utils/` 디렉토리, 날짜 포맷 담당.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `components/article-preview.tsx` | 호출 | 글 카드의 작성일 표시 |
| `pages/article-page.tsx` | 호출 | 본문 작성일 + 댓글 작성일 |

---

### 0. 모듈 본문 (import 없음)

본 파일은 import 구문이 없고 함수 1개만 export 한다.

---

### 1. `formatArticleDate(iso: string): string`

```typescript
export function formatArticleDate(iso: string): string {
  return new Date(iso).toLocaleDateString("en-US", {
    year: "numeric",
    month: "long",
    day: "numeric",
  });
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `function formatArticleDate(iso: string): string` | 입력은 ISO 8601 문자열 (`"2026-05-20T..."`), 출력은 표시용 문자열 | 시그니처가 명확 — 타입만 봐도 무엇을 하는지 짐작 가능 | #9 |
| 2 | `new Date(iso)` | ISO → Date 객체로 파싱 | invalid 문자열이면 Invalid Date가 되지만, 본 프로젝트는 백엔드가 항상 유효한 ISO를 보낸다는 가정 | #14 |
| 2~6 | `.toLocaleDateString("en-US", {...})` | 영문 long-form 날짜 | locale을 명시해 사용자 OS 설정 영향 차단. "May 20, 2026" 형식. | #14 |

---

### 💡 주니어 팁

- 사용자가 한국인이어도 RealWorld 스펙대로 영문 날짜를 표시. locale을 명시하지 않으면 OS 설정에 따라 "2026. 5. 20." 같이 바뀐다.
- `<time dateTime={iso}>{formatArticleDate(iso)}</time>` 형태로 쓰면 a11y/SEO에 좋다 — 기계는 ISO를, 사람은 포맷된 문자열을 본다.
