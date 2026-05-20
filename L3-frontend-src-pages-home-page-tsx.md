# 🔬 frontend/src/pages/home-page.tsx

## 🔬 frontend/src/pages/home-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/home-page.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #8 복잡성, #10 오류 처리
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 글 목록의 메인 페이지. Global/Your/Tag 3종 피드 + 페이지네이션 + 인기 태그 사이드바.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/` 경로 — 사용자가 가장 자주 보는 화면. 비로그인 시에는 Global 피드만, 로그인 시에는 Your 피드 기본.
**L2 패키지에서**: `pages/` — Article 도메인의 목록.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/articles.ts` | call | listArticlesApi, feedArticlesApi |
| `api/tags.ts` | call | getTagsApi (사이드바) |
| `components/article-preview.tsx` | render | 카드 목록 |
| `components/pagination.tsx` | render | 페이지 번호 |
| `components/state/{loading,empty}-state.tsx` | render | 비동기 상태 |

---

### 0. import + state

```typescript
import { useState, useEffect } from "react";
import { useAuth } from "@/hooks/use-auth";
import { listArticlesApi, feedArticlesApi, type Article } from "@/api/articles";
import { getTagsApi } from "@/api/tags";
import ArticlePreview from "@/components/article-preview";
import Pagination from "@/components/pagination";
import LoadingState from "@/components/state/loading-state";
import EmptyState from "@/components/state/empty-state";
import styles from "./home-page.module.css";

const ARTICLES_PER_PAGE = 10;

type FeedTab = "your" | "global" | "tag";

function HomePage() {
  const { isAuthenticated } = useAuth();
  const [activeTab, setActiveTab] = useState<FeedTab>(isAuthenticated ? "your" : "global");
  const [selectedTag, setSelectedTag] = useState("");
  const [articles, setArticles] = useState<Article[]>([]);
  const [articlesCount, setArticlesCount] = useState(0);
  const [currentPage, setCurrentPage] = useState(1);
  const [loading, setLoading] = useState(true);
  const [tags, setTags] = useState<string[]>([]);
  const [tagsLoading, setTagsLoading] = useState(true);
  ...
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 12 | `ARTICLES_PER_PAGE = 10` 상수 | 매직 넘버 회피 | 변경 시 한 곳만 |
| 14 | `FeedTab` literal union | 3가지 피드 종류 | TypeScript narrowing |
| 17 | `activeTab` 초기값 — 인증 여부에 따라 분기 | UX | 비로그인 → "your"는 의미 없으니 "global" |

---

### 1. `useEffect([])` — 태그 사이드바 로딩 (1회)

```typescript
useEffect(() => {
  let cancelled = false;
  setTagsLoading(true);
  getTagsApi()
    .then((res) => { if (!cancelled) setTags(res); })
    .catch(() => { if (!cancelled) setTags([]); })
    .finally(() => { if (!cancelled) setTagsLoading(false); });
  return () => { cancelled = true; };
}, []);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | deps `[]` | mount 시 1번만 | 태그 목록은 자주 안 바뀜 | #6 |
| 2 | `cancelled = false` flag | 비동기 cleanup | StrictMode 더블 호출 안전 | #10 |
| 3~6 | promise chain | 성공/실패/완료 분기 | 실패 시 빈 배열로 graceful | #10 |
| 7 | cleanup 함수에서 cancelled = true | unmount 시 결과 무시 | setState on unmounted 방지 | #10 |

---

### 2. `useEffect([isAuthenticated, activeTab])` — 인증 변경 시 탭 보정

```typescript
useEffect(() => {
  if (!isAuthenticated && activeTab === "your") {
    setActiveTab("global");
  }
}, [isAuthenticated, activeTab]);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | 로그아웃하면 "your" 탭이 의미 없음 | 자동 "global"로 보정 | UX | #7 |

---

### 3. `useEffect([activeTab, currentPage, selectedTag])` — 핵심 데이터 로딩

```typescript
useEffect(() => {
  let cancelled = false;
  setLoading(true);
  const offset = (currentPage - 1) * ARTICLES_PER_PAGE;

  let request: Promise<{ articles: Article[]; articlesCount: number }>;

  if (activeTab === "your") {
    request = feedArticlesApi(ARTICLES_PER_PAGE, offset);
  } else if (activeTab === "tag" && selectedTag) {
    request = listArticlesApi({ tag: selectedTag, limit: ARTICLES_PER_PAGE, offset });
  } else {
    request = listArticlesApi({ limit: ARTICLES_PER_PAGE, offset });
  }

  request
    .then((res) => {
      if (cancelled) return;
      setArticles(res.articles);
      setArticlesCount(res.articlesCount);
    })
    .catch(() => {
      if (cancelled) return;
      setArticles([]);
      setArticlesCount(0);
    })
    .finally(() => { if (!cancelled) setLoading(false); });
  return () => { cancelled = true; };
}, [activeTab, currentPage, selectedTag]);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 4 | `offset = (page - 1) * 10` | 페이지네이션 변환 | 1-based page → 0-based offset | #7 |
| 6~13 | request 변수에 Promise 할당 | 3가지 endpoint 통합 | 분기 후 공통 `.then/.catch` | #8 |
| 8 | "your" → feedArticlesApi | 팔로우한 사람만 | 인증 필요 | #7 |
| 10 | "tag" + 선택된 태그 | tag 필터 적용 | RealWorld API 표준 | #7 |
| 12 | else — 전체 글 | 기본 global | params 없으면 전체 | #7 |
| 15~20 | 결과 → state | cancelled 체크 | unmount/재요청 안전 | #10 |
| 21~25 | 실패 시 빈 결과 | UI가 EmptyState 표시 | graceful degradation | #10 |

---

### 4. `handleTagClick(tag)` + `handleTabClick(tab)`

```typescript
function handleTagClick(tag: string) {
  setSelectedTag(tag);
  setActiveTab("tag");
  setCurrentPage(1);
}

function handleTabClick(tab: FeedTab) {
  setActiveTab(tab);
  setCurrentPage(1);
  if (tab !== "tag") setSelectedTag("");
}
```

| 함수 | 의도 | 설명 |
|------|------|------|
| handleTagClick | 사이드바 태그 클릭 | tag 저장 + 탭을 "tag"로 전환 + 페이지 리셋 |
| handleTabClick | 탭 버튼 클릭 | 탭 전환 + 페이지 리셋 + tag 외 탭이면 selectedTag 클리어 |

페이지 리셋이 중요 — 5페이지 보다가 다른 탭으로 가면 5페이지가 없을 수 있음.

---

### 5. JSX — 탭 + Article 리스트 + Pagination + Sidebar

```typescript
return (
  <div className="home-page">
    {!isAuthenticated && (
      <div className={styles.banner}>
        <div className="container">
          <h1 className={styles.bannerTitle}>conduit</h1>
          <p className={styles.bannerSubtitle}>A place to share your knowledge.</p>
        </div>
      </div>
    )}

    <div className="container page">
      <div className="row">
        <div className="col-md-9">
          {/* Feed Tabs */}
          <nav className={styles.feedToggle} aria-label="Article feeds">
            <ul role="tablist">
              {isAuthenticated && <li role="presentation">...Your Feed...</li>}
              <li role="presentation">...Global Feed...</li>
              {activeTab === "tag" && selectedTag && <li role="presentation">...# {selectedTag}...</li>}
            </ul>
          </nav>

          {/* Articles */}
          {loading ? <LoadingState label="Loading articles..." />
            : articles.length === 0 ? <EmptyState icon="📰" title="..." hint="..." />
            : articles.map((article) => <ArticlePreview key={article.slug} article={article} />)
          }

          <Pagination totalPages={Math.ceil(articlesCount / ARTICLES_PER_PAGE)}
                      currentPage={currentPage} onPageChange={setCurrentPage} />
        </div>

        <div className="col-md-3">
          <TagSidebar tags={tags} loading={tagsLoading} onTagClick={handleTagClick} />
        </div>
      </div>
    </div>
  </div>
);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 3~9 | 비로그인 banner | 마케팅 슬로건 | UX — 신규 방문자에게 매체 소개 | #14 |
| 16~22 | `role="tablist"` + `role="tab"` | a11y tablist 패턴 | 스크린 리더가 탭 그룹 인식 | #14 |
| 26~30 | 3단 분기 (loading/empty/list) | components/state 활용 | 표준 4단(loading/error/empty/data) | #7 |
| 33~34 | Pagination — totalPages 계산 | ceil로 마지막 페이지 포함 | (articlesCount / per_page)는 분수일 수 있음 | #7 |

---

### 6. `TagSidebar` (sub-component, 같은 파일)

```typescript
function TagSidebar({ tags, loading, onTagClick }: {
  tags: string[]; loading: boolean; onTagClick: (tag: string) => void;
}) {
  return (
    <aside className={styles.sidebar} aria-labelledby="popular-tags-title">
      <p id="popular-tags-title" className={styles.sidebarTitle}>Popular Tags</p>
      {loading ? <LoadingState label="Loading tags..." size="sm" />
        : tags.length === 0 ? <p className={styles.sidebarEmpty}>No tags yet.</p>
        : <div className={styles.tagListSidebar}>
            {tags.map((tag) => (
              <button key={tag} className={styles.sidebarTag}
                      onClick={() => onTagClick(tag)}
                      aria-label={`Filter by ${tag} tag`}>{tag}</button>
            ))}
          </div>
      }
    </aside>
  );
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 4 | `<aside aria-labelledby="popular-tags-title">` | a11y — 제목과 영역 연결 | 스크린 리더가 영역 이름 인식 |
| 5 | `id="popular-tags-title"` | 연결 대상 | 위 aria-labelledby와 매칭 |
| 8 | 3단 분기 | loading/empty/list | TagSidebar도 표준 패턴 따름 |

---

### 💡 주니어 팁

- **여러 useEffect로 책임 분리**: 1) 태그 로딩 (1회), 2) 탭 보정, 3) 글 로딩 (의존성 3개). 합치면 의존성이 너무 많아짐. 각각의 책임이 명확하면 분리가 더 안전.
- **`offset = (page - 1) * per_page`**: 1-based UI vs 0-based API. 변환을 한 곳에서.
- **cancellation flag 패턴**: useEffect에서 비동기 호출 시 거의 항상 필요. StrictMode + 빠른 탭 전환 시 race condition 방지.
- **sub-component를 같은 파일에**: TagSidebar는 HomePage 외에서 안 쓰임. 분리할 가치 낮음. 같은 파일에 정의해서 import 단순화.
