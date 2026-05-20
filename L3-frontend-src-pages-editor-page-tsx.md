# 🔬 frontend/src/pages/editor-page.tsx

## 🔬 frontend/src/pages/editor-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/editor-page.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #10 오류 처리
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: Article 작성/편집 통합 페이지. `useParams`로 slug 유무를 보고 신규/편집 분기. 태그는 Enter로 추가 / × 클릭으로 삭제.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/editor` (신규) 또는 `/editor/:slug` (편집). 같은 컴포넌트가 두 URL을 처리.
**L2 패키지에서**: `pages/` — Article 도메인의 작성/편집.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/articles.ts` | call | createArticleApi, updateArticleApi, getArticleApi |
| `utils/errors.ts`, `components/state/error-state.tsx` | use | 에러 표시 |
| `pages/article-page.tsx` | next | 저장 성공 시 navigate |

---

### 0. import + state

```typescript
import { useState, useEffect, FormEvent, KeyboardEvent } from "react";
import { useNavigate, useParams } from "react-router-dom";
import { createArticleApi, getArticleApi, updateArticleApi } from "@/api/articles";
import { parseApiErrors } from "@/utils/errors";
import ErrorState from "@/components/state/error-state";
import styles from "./editor-page.module.css";

function EditorPage() {
  const { slug } = useParams<{ slug: string }>();
  const isEdit = Boolean(slug);

  const [title, setTitle] = useState("");
  const [description, setDescription] = useState("");
  const [body, setBody] = useState("");
  const [tagInput, setTagInput] = useState("");
  const [tagList, setTagList] = useState<string[]>([]);
  const [errors, setErrors] = useState<string[]>([]);
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();
  ...
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 9 | `useParams<{ slug: string }>()` | URL의 :slug 추출 (없으면 undefined) | TypeScript generic으로 타입 지정 |
| 10 | `isEdit = Boolean(slug)` | 신규/편집 분기 | derived state — useState 불필요 |
| 11~17 | 7개 state | title/description/body는 article의 핵심, tagInput/tagList는 태그 UX 분리 | |

---

### 1. `useEffect([slug])` — 편집 모드에서 기존 데이터 로딩

```typescript
useEffect(() => {
  if (slug) {
    getArticleApi(slug).then((article) => {
      setTitle(article.title);
      setDescription(article.description);
      setBody(article.body);
      setTagList(article.tagList);
    });
  }
}, [slug]);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `if (slug)` | 신규(slug undefined)면 호출 안 함 | 빈 폼 그대로 | #6 |
| 3~7 | 4개 setState | 기존 article 필드를 폼에 채움 | tagList는 처음 한 번만 — 편집 후 변경 안 됨 (UpdateArticleFields에 tagList 없음) | #7 |
| — | `cancelled` flag 미사용 | 빠른 race condition 가능 | 본 페이지는 slug가 바뀌는 일이 드물어 무시 가능. 다만 일관성 측면에서 다른 페이지처럼 추가하면 더 안전. | #10 |

---

### 2. `handleTagKeyDown(e)` + `removeTag(tag)`

```typescript
function handleTagKeyDown(e: KeyboardEvent<HTMLInputElement>) {
  if (e.key === "Enter") {
    e.preventDefault();
    const tag = tagInput.trim();
    if (tag && !tagList.includes(tag)) {
      setTagList([...tagList, tag]);
    }
    setTagInput("");
  }
}

function removeTag(tag: string) {
  setTagList(tagList.filter((t) => t !== tag));
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `e.key === "Enter"` | Enter 키만 처리 | 다른 키는 일반 입력 | #6 |
| 3 | `preventDefault()` | Enter가 form 제출 트리거 | tag 입력 vs form 제출 분리 | #7 |
| 4 | `.trim()` | 공백 제거 | "  " 같은 빈 태그 방지 | #14 |
| 5 | `!tagList.includes(tag)` | 중복 방지 | tag는 unique | #14 |
| 6 | spread로 새 배열 생성 | immutable update | React state 갱신 | #6 |
| 7 | `setTagInput("")` | 입력 클리어 | UX — 다음 태그 입력 준비 | #14 |
| 12 | `.filter()` | immutable 삭제 | 원본 배열 보존 | #14 |

---

### 3. `handleSubmit(e)`

```typescript
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  setErrors([]);
  setLoading(true);

  try {
    let article;
    if (isEdit && slug) {
      article = await updateArticleApi(slug, { title, description, body });
    } else {
      article = await createArticleApi({ title, description, body, tagList });
    }
    navigate(`/article/${article.slug}`);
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
| 7 | `let article` | 분기 결과를 받기 위해 let | const는 if/else 안에서 분기 불가 | #14 |
| 8~9 | 편집 모드 — update | tagList 안 보냄 (UpdateArticleFields에 없음) | RealWorld 스펙 — tag 편집 불허 | #7 |
| 10~11 | 신규 모드 — create | tagList 포함 | tagList는 신규 작성 시에만 입력 가능 | #7 |
| 12 | `navigate(\`/article/${article.slug}\`)` | 작성/편집한 글 페이지로 이동 | 신규 작성 시 백엔드가 slug 생성 → 응답으로 받음 | #7 |

---

### 4. JSX 핵심 부분 (태그 UI)

```typescript
<fieldset className="form-group">
  <input
    className="form-control"
    type="text"
    placeholder="Enter tags"
    value={tagInput}
    onChange={(e) => setTagInput(e.target.value)}
    onKeyDown={handleTagKeyDown}
  />
  <div className={styles.tagList}>
    {tagList.map((tag) => (
      <span key={tag} className={styles.tag}>
        <button
          type="button"
          className={styles.tagDelete}
          onClick={() => removeTag(tag)}
          aria-label={`Remove ${tag} tag`}
        >
          <span aria-hidden="true">×</span>
        </button>
        {tag}
      </span>
    ))}
  </div>
</fieldset>
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 6 | `onKeyDown={handleTagKeyDown}` | Enter 감지 | onKeyPress는 deprecated | #14 |
| 11 | `key={tag}` | 자연키 사용 | tag 자체가 unique | #14 |
| 13 | `type="button"` | form submit 방지 | settings-page와 동일 패턴 | #14 |
| 16 | `aria-label={\`Remove ${tag} tag\`}` | 스크린 리더용 | × 만으로는 의미 안 전달 | #14 |

---

### 💡 주니어 팁

- **신규 vs 편집을 같은 컴포넌트로**: `useParams`로 slug 유무만 보고 분기. 80%가 동일한 UI라 분리 안 함.
- **tag 입력 UX**: Enter로 추가, × 클릭으로 삭제. 단순하고 직관적. enter 외 콤마 등은 다국어 사용자 혼란 가능 — Enter만 받음.
- **`isEdit && slug` 조건의 의미**: 둘 다 체크하는 이유 — TypeScript 타입 좁히기. `isEdit = true`만으로는 slug가 undefined일 가능성을 TS가 못 좁힘.

### ❌ 흔한 실수

- 편집 시 tagList를 보냄 → 백엔드 거부 또는 무시. RealWorld API 가이드를 따라 update body에는 tagList 제외.
- `useEffect`에 cancellation flag 미사용 — 본 페이지는 race condition 위험이 낮으나, 다른 페이지와 일관성 맞춰 추가하는 게 안전.
