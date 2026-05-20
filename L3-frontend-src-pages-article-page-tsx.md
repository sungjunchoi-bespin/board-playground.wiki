# 🔬 frontend/src/pages/article-page.tsx

## 🔬 frontend/src/pages/article-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/article-page.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #10 오류 처리, #11 보안
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: Article 본문 + 작성자 액션(편집/삭제) + 댓글 섹션을 모두 담은 페이지. `marked`로 Markdown → HTML. `CommentSection`·`CommentCard` 두 sub-component를 같은 파일에 내포.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: `/article/:slug` 경로. Article 도메인의 read + comment 도메인 진입점.
**L2 패키지에서**: `pages/` — 가장 큰 파일 중 하나 (300줄).

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/articles.ts` | call | getArticleApi, deleteArticleApi |
| `api/comments.ts` | call | list/add/delete |
| `components/favorite-button.tsx` | render | size="lg" 큰 버튼 |
| `components/state/{loading,empty}-state.tsx` | render | 로딩/빈 상태 |
| `marked` | use | Markdown → HTML |

---

### 0. import + state

```typescript
import { useState, useEffect, useMemo } from "react";
import { useParams, useNavigate, Link } from "react-router-dom";
import { marked } from "marked";
import { useAuth } from "@/hooks/use-auth";
import { getArticleApi, deleteArticleApi, type Article } from "@/api/articles";
import FavoriteButton from "@/components/favorite-button";
import LoadingState from "@/components/state/loading-state";
import EmptyState from "@/components/state/empty-state";
import { DEFAULT_AVATAR } from "@/constants";
import { formatArticleDate } from "@/utils/date";
import {
  listCommentsApi, addCommentApi, deleteCommentApi, type Comment,
} from "@/api/comments";
import styles from "./article-page.module.css";

function ArticlePage() {
  const { slug } = useParams<{ slug: string }>();
  const [article, setArticle] = useState<Article | null>(null);
  const [loading, setLoading] = useState(true);
  const [deleting, setDeleting] = useState(false);
  const { user } = useAuth();
  const navigate = useNavigate();
  ...
}
```

가장 많은 import — Article + Comment 두 도메인을 다룸.

---

### 1. `useEffect([slug])` — Article 로딩

```typescript
useEffect(() => {
  if (!slug) return;
  let cancelled = false;
  setLoading(true);
  getArticleApi(slug)
    .then((res) => { if (!cancelled) setArticle(res); })
    .catch(() => { if (!cancelled) setArticle(null); })
    .finally(() => { if (!cancelled) setLoading(false); });
  return () => { cancelled = true; };
}, [slug]);
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | slug 없으면 일찍 return | URL이 잘못된 경우 — UI는 loading=true 유지하지만 effect 안 함 |
| — | HomePage와 동일 cancellation 패턴 | |

---

### 2. `handleDelete()`

```typescript
async function handleDelete() {
  if (!slug || !confirm("Are you sure you want to delete this article?")) return;
  setDeleting(true);
  try {
    await deleteArticleApi(slug);
    navigate("/");
  } catch {
    setDeleting(false);
  }
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `confirm(...)` 네이티브 다이얼로그 | 실수 삭제 방지 | 학습용 단순화 — 프로덕션은 커스텀 모달 권장 | #7 |
| 5 | API 성공 시 navigate("/") | 삭제된 글 페이지에 머무를 수 없음 | UX | #7 |
| 7~9 | 실패 시 setDeleting(false) | 다시 시도 가능 | finally 없음 — 성공 시 컴포넌트 unmount되어 setState 의미 없음 | #10 |

---

### 3. 로딩/없음 분기 + `useMemo` 본문 HTML

```typescript
if (loading) {
  return <div className="article-page"><div className="container page">
    <LoadingState label="Loading article..." size="lg" /></div></div>;
}

if (!article) {
  return <div className="article-page"><div className="container page">
    <EmptyState icon="🔍" title="Article not found." hint="..." /></div></div>;
}

const isAuthor = user?.username === article.author.username;
const formattedDate = formatArticleDate(article.createdAt);
const bodyHtml = useMemo(() => marked.parse(article.body) as string, [article.body]);
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1~3 | early return — loading | JSX 트리에서 분기 줄임 | 명료성 | #14 |
| 5~7 | early return — 글 없음 | 404 대신 EmptyState | UX 친화 | #14 |
| 10 | `user?.username === article.author.username` | optional chaining + 비교 | 비로그인이면 isAuthor=false | #14 |
| 12 | `useMemo([article.body])` | body 변경 시에만 재계산 | marked.parse는 비용 있음 — 매 렌더마다 호출하지 않게 | #8 |

⚠️ **React Rules of Hooks 주의**: useMemo가 if 분기 *뒤*에 있음 — hooks는 항상 같은 순서로 호출돼야 함. 위 코드는 early return이 있을 때 hook 호출 순서가 달라질 수 있다. 본 파일은 LoadingState/EmptyState 분기 후 useMemo가 호출되는데, loading→false 또는 article→null 분기를 거치면 매 렌더 hooks 순서가 바뀜. **실제로는 React가 경고를 낼 수 있는 코드 — 후속 리팩토링 항목.**

---

### 4. JSX — Banner + Body + Comments

```typescript
return (
  <div className="article-page">
    <div className={styles.banner}>
      <div className="container">
        <h1 className={styles.bannerTitle}>{article.title}</h1>
        <div className={styles.articleMeta}>
          {/* Author info + actions */}
          <Link to={`/profile/${article.author.username}`}>
            <img src={article.author.image || DEFAULT_AVATAR} alt="" />
          </Link>
          <div>
            <Link to={`/profile/${article.author.username}`}>{article.author.username}</Link>
            <span>{formattedDate}</span>
          </div>
          {isAuthor ? (
            <div>
              <Link to={`/editor/${article.slug}`}>Edit Article</Link>
              <button onClick={handleDelete} disabled={deleting}>Delete Article</button>
            </div>
          ) : (
            <FavoriteButton slug={article.slug} favorited={article.favorited}
                            favoritesCount={article.favoritesCount} size="lg"
                            onToggled={(fav, cnt) =>
                              setArticle((prev) =>
                                prev ? { ...prev, favorited: fav, favoritesCount: cnt } : prev,
                              )
                            } />
          )}
        </div>
      </div>
    </div>

    <div className="container page">
      <div className={styles.articleContent}>
        <div className={styles.articleBody}
             dangerouslySetInnerHTML={{ __html: bodyHtml }} />
        <div className={styles.tagList}>
          {article.tagList.map((tag) => (
            <span key={tag} className={styles.tag}>{tag}</span>
          ))}
        </div>
      </div>
      <hr />
      <CommentSection slug={slug!} />
    </div>
  </div>
);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 13~17 | isAuthor 분기 — 편집/삭제 vs ♥ | 권한 기반 UI | 백엔드도 같이 검증 (보안) | #11 |
| 19~26 | FavoriteButton `onToggled` 콜백 | 부모 article 상태 갱신 | 새 array spread로 immutable update | #6 |
| 35 | `dangerouslySetInnerHTML={{ __html: bodyHtml }}` | 마크다운 → HTML 주입 | XSS 위험 — marked가 신뢰할 수 있는 sanitization 한다는 가정 | #11 |
| 44 | `<CommentSection slug={slug!} />` | sub-component 호출 | slug는 위에서 분기로 보장됨 (! assertion) | #6 |

---

### 5. `CommentSection({ slug })` (sub-component)

```typescript
function CommentSection({ slug }: { slug: string }) {
  const { user, isAuthenticated } = useAuth();
  const [comments, setComments] = useState<Comment[]>([]);
  const [commentBody, setCommentBody] = useState("");
  const [posting, setPosting] = useState(false);

  useEffect(() => {
    let cancelled = false;
    listCommentsApi(slug)
      .then((res) => { if (!cancelled) setComments(res); })
      .catch(() => {});
    return () => { cancelled = true; };
  }, [slug]);

  async function handlePostComment(e: React.FormEvent) {
    e.preventDefault();
    if (!commentBody.trim() || posting) return;
    setPosting(true);
    try {
      const newComment = await addCommentApi(slug, commentBody);
      setComments((prev) => [newComment, ...prev]);
      setCommentBody("");
    } catch { /* ignore */ } finally { setPosting(false); }
  }

  async function handleDeleteComment(id: number) {
    try {
      await deleteCommentApi(slug, id);
      setComments((prev) => prev.filter((c) => c.id !== id));
    } catch { /* ignore */ }
  }

  return ( /* JSX: form + comment list */ );
}
```

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 18 | `setComments((prev) => [newComment, ...prev])` | 새 댓글을 맨 위에 prepend | 함수형 setState — 이전 상태 안전하게 사용 | #6 |
| 19 | `setCommentBody("")` | 입력 클리어 | UX | #7 |
| 28 | `setComments((prev) => prev.filter(...))` | id로 제거 | immutable | #6 |

---

### 6. `CommentCard({ comment, currentUsername, onDelete })`

```typescript
function CommentCard({ comment, currentUsername, onDelete }: {
  comment: Comment; currentUsername?: string; onDelete: (id: number) => void;
}) {
  const isOwn = currentUsername === comment.author.username;
  return (
    <div>
      <div>{comment.body}</div>
      <Link to={`/profile/${comment.author.username}`}>{comment.author.username}</Link>
      <span>{formatArticleDate(comment.createdAt)}</span>
      {isOwn && <button onClick={() => onDelete(comment.id)}>🗑</button>}
    </div>
  );
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 3 | `currentUsername === comment.author.username` | 본인 댓글이면 삭제 버튼 표시 |
| 10 | 콜백 호출 | 부모(CommentSection)가 실제 삭제 처리 |

---

### 💡 주니어 팁

- **한 파일에 3개 컴포넌트**: ArticlePage + CommentSection + CommentCard. 같은 페이지에서만 쓰이는 sub-component는 분리할 가치가 낮음.
- **`useMemo` 위치 주의**: early return 후 hooks 호출은 React Rules of Hooks 위반 가능성. 본 파일은 잠재적 버그.
- **`dangerouslySetInnerHTML` 사용 시**: marked가 신뢰할 수 있는지 확인. 사용자 입력을 그대로 HTML로 주입하면 XSS. marked는 기본적으로 escape하지만 옵션에 따라 달라질 수 있음.

### 🔒 보안

- 본문은 marked로 렌더 — XSS는 marked의 sanitization에 의존. 프로덕션은 DOMPurify 같은 추가 sanitizer 권장.
- 삭제 액션은 백엔드도 권한 체크 필수. UI의 isAuthor 분기는 UX용일 뿐 보안 경계 아님.

### ❌ 흔한 실수

- early return 후 hooks 호출 → React 경고. 위의 `useMemo`가 그런 케이스.
- comment list에 cancellation flag만 있고 setComments 호출 시 안 씀 — 일관성 부족. 본 코드는 cancelled를 선언하고도 promise resolution에서 안 씀. cleanup 무효.
