# 🔬 frontend/src/components/article-preview.tsx

## 🔬 frontend/src/components/article-preview.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/article-preview.tsx`
> 리뷰 기준: #6 설계, #9 네이밍, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: Article 1개를 카드 형태로 보여주는 재사용 컴포넌트. HomePage와 ProfilePage가 동일하게 사용.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 글 목록 화면의 핵심 단위 — Article 한 건 → 카드 한 장.
**L2 패키지에서**: `components/` 의 도메인 카드.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/home-page.tsx` | render | `articles.map(<ArticlePreview key=...>)` |
| `pages/profile-page.tsx` | render | 동일 패턴 |
| `components/favorite-button.tsx` | 내포 | 카드 우측 상단의 ♥ 버튼 |
| `api/articles.ts` | type | `Article` import |
| `constants.ts`, `utils/date.ts` | use | DEFAULT_AVATAR, formatArticleDate |

---

### 0. import + props 타입

```typescript
import { Link } from "react-router-dom";
import type { Article } from "@/api/articles";
import FavoriteButton from "@/components/favorite-button";
import { DEFAULT_AVATAR } from "@/constants";
import { formatArticleDate } from "@/utils/date";
import styles from "./article-preview.module.css";

interface ArticlePreviewProps {
  article: Article;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | `import type` | 런타임 import 없음 — bundle 크기 최적화 |
| 6 | CSS Module import | default — `styles.foo` 형태로 사용 |
| 8~10 | props는 article 1개만 | 단순/직교적 — 부모가 필요한 동작은 FavoriteButton이 내부에서 처리 |

---

### 1. `ArticlePreview({ article })`

```typescript
export default function ArticlePreview({ article }: ArticlePreviewProps) {
  return (
    <article className={styles.articlePreview}>
      <div className={styles.articleMeta}>
        <Link to={`/profile/${article.author.username}`}>
          <img className={styles.authorImage}
               src={article.author.image || DEFAULT_AVATAR} alt="" />
        </Link>
        <div className={styles.authorInfo}>
          <Link to={`/profile/${article.author.username}`} className={styles.authorName}>
            {article.author.username}
          </Link>
          <time className={styles.articleDate} dateTime={article.createdAt}>
            {formatArticleDate(article.createdAt)}
          </time>
        </div>
        <FavoriteButton slug={article.slug} favorited={article.favorited}
                        favoritesCount={article.favoritesCount} />
      </div>
      <Link to={`/article/${article.slug}`} className={styles.previewLink}>
        <h2 className={styles.previewTitle}>{article.title}</h2>
        <p className={styles.previewDescription}>{article.description}</p>
        <div className={styles.readMore}>
          <span className={styles.readMoreText}>Read more...</span>
          {article.tagList.length > 0 && (
            <ul className={styles.previewTagList} aria-label="Article tags">
              {article.tagList.map((tag) => (
                <li key={tag} className={styles.previewTag}>{tag}</li>
              ))}
            </ul>
          )}
        </div>
      </Link>
    </article>
  );
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 3 | `<article>` 시맨틱 태그 | 검색엔진/스크린 리더 친화 | 단일 글 단위임을 명시 | #14 |
| 5~6 | `article.author.image \|\| DEFAULT_AVATAR` | 이미지 없을 때 fallback | constants.ts의 단일 값 사용 | #9 |
| 7 | `alt=""` | 옆에 username 텍스트 있어 중복 회피 | a11y 베스트 프랙티스 | #14 |
| 13 | `<time dateTime={...}>` | 기계는 ISO, 사람은 포맷된 문자열 | SEO + a11y | #14 |
| 18 | `<FavoriteButton ...>` | 카드 내부에서 자체적으로 동작 | 부모가 onClick 등 핸들러 안 넘김 — 컴포넌트 자체가 self-contained | #6 |
| 21 | `<Link to={\`/article/${article.slug}\`}>` | 카드 전체가 글 상세로 이동 | 큰 클릭 영역 — UX 친화 | #6 |
| 26~31 | tagList 조건부 렌더 | 태그 없으면 ul 자체 안 만듦 | 빈 ul이 a11y 도구에 노이즈 | #14 |
| 28 | `aria-label="Article tags"` | 시맨틱 부족한 ul에 의미 부여 | 스크린 리더 안내 개선 | #14 |
| 29 | `key={tag}` | React 리스트 key | tag 이름이 unique 보장 (백엔드 합의) | #14 |

---

### 💡 주니어 팁

- **카드 = self-contained**: ArticlePreview는 자기가 받은 article만 갖고 모든 걸 그린다. 부모는 그저 article을 넘기면 끝. 재사용성↑.
- **`<Link>` 중첩 안 됨**: 카드 안에 author Link + Article Link 2개. JSX 트리에서 `<a>` 안에 `<a>`는 HTML 표준 위반. 본 컴포넌트는 둘이 형제 관계라 OK — `articleMeta`(author) 아래에 `previewLink`(article).
- **fallback 이미지는 한 군데서**: DEFAULT_AVATAR을 카드 컴포넌트마다 새 URL로 적으면 일관성 깨짐. constants.ts 한 곳만 수정하면 됨.

### ❌ 흔한 실수

- key에 array index 사용. 정렬/필터링 시 React가 잘못 재사용. 본 컴포넌트는 slug/tag 같은 자연키 사용 — 정답.
