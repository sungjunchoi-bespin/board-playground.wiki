# 🔬 frontend/src/pages/profile-page.tsx

## 🔬 frontend/src/pages/profile-page.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/pages/profile-page.tsx`
> 리뷰 기준: #6 설계, #7 기능성, #8 복잡성, #10 오류 처리
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 사용자 공개 프로필 + 작성/좋아요한 글 목록. 두 URL (`/profile/:u` vs `/profile/:u/favorites`)을 같은 컴포넌트로 처리하고 `useLocation`으로 탭 판정.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 사용자 도메인의 공개 페이지. 본인이면 Settings 링크, 타인이면 Follow/Unfollow 버튼.
**L2 패키지에서**: `pages/` — Profile + Article 두 도메인 결합.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `api/profiles.ts` | call | get/follow/unfollow |
| `api/articles.ts` | call | listArticlesApi (author/favorited 필터) |
| `components/article-preview.tsx`, `pagination.tsx`, `state/*` | render | HomePage와 동일 패턴 |

---

### 0. import + state

```typescript
import { useState, useEffect } from "react";
import { useParams, useLocation, Link } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
import { getProfileApi, followUserApi, unfollowUserApi, type Profile } from "@/api/profiles";
import { listArticlesApi, type Article } from "@/api/articles";
import ArticlePreview from "@/components/article-preview";
import Pagination from "@/components/pagination";
import LoadingState from "@/components/state/loading-state";
import EmptyState from "@/components/state/empty-state";
import { DEFAULT_AVATAR } from "@/constants";
import styles from "./profile-page.module.css";

const ARTICLES_PER_PAGE = 10;

type TabType = "my" | "favorited";

function ProfilePage() {
  const { username } = useParams<{ username: string }>();
  const location = useLocation();
  const { user, isAuthenticated } = useAuth();

  const [profile, setProfile] = useState<Profile | null>(null);
  const [loading, setLoading] = useState(true);
  const [articles, setArticles] = useState<Article[]>([]);
  const [articlesCount, setArticlesCount] = useState(0);
  const [currentPage, setCurrentPage] = useState(1);
  const [articlesLoading, setArticlesLoading] = useState(true);
  const [followLoading, setFollowLoading] = useState(false);

  const isFavoritesRoute = location.pathname.endsWith("/favorites");
  const activeTab: TabType = isFavoritesRoute ? "favorited" : "my";
  const isOwnProfile = user?.username === username;
  ...
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 15 | `TabType = "my" \| "favorited"` literal union | 2가지 탭 종류 |
| 19 | `location.pathname.endsWith("/favorites")` | URL로 탭 판정 | URL이 SoT — 새로고침/공유 안전 |
| 20 | `activeTab` derived | useState 안 씀 | 항상 URL에서 계산 가능 |
| 21 | `isOwnProfile` derived | useAuth().user와 path username 비교 | 본인 프로필 UI 분기용 |

---

### 1. `useEffect([username])` — Profile 로딩

```typescript
useEffect(() => {
  if (!username) return;
  let cancelled = false;
  setLoading(true);
  getProfileApi(username)
    .then((res) => { if (!cancelled) setProfile(res); })
    .catch(() => { if (!cancelled) setProfile(null); })
    .finally(() => { if (!cancelled) setLoading(false); });
  return () => { cancelled = true; };
}, [username]);
```

HomePage/ArticlePage와 동일한 cancellation 패턴.

---

### 2. `useEffect([username, activeTab, currentPage])` — 글 목록 로딩

```typescript
useEffect(() => {
  if (!username) return;
  let cancelled = false;
  setArticlesLoading(true);
  const offset = (currentPage - 1) * ARTICLES_PER_PAGE;
  const params = activeTab === "favorited"
    ? { favorited: username, limit: ARTICLES_PER_PAGE, offset }
    : { author: username, limit: ARTICLES_PER_PAGE, offset };

  listArticlesApi(params)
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
    .finally(() => { if (!cancelled) setArticlesLoading(false); });
  return () => { cancelled = true; };
}, [username, activeTab, currentPage]);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 6~8 | `favorited` vs `author` filter | API params 분기 | RealWorld 표준 | #7 |
| 10 | `listArticlesApi(params)` | 분기 결과 객체를 그대로 전달 | api 함수는 params 객체 그대로 받음 | #6 |

---

### 3. `useEffect([activeTab])` — 탭 변경 시 페이지 리셋

```typescript
useEffect(() => {
  setCurrentPage(1);
}, [activeTab]);
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | 탭 바뀌면 페이지 1로 | UX — 다른 탭에서 5페이지 보다 my 탭으로 가면 5페이지가 없을 수 있음 |

---

### 4. `handleFollowToggle()`

```typescript
async function handleFollowToggle() {
  if (!username || !profile || followLoading) return;
  setFollowLoading(true);
  try {
    const updated = profile.following
      ? await unfollowUserApi(username)
      : await followUserApi(username);
    setProfile(updated);
  } catch { /* ignore */ } finally { setFollowLoading(false); }
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | guard: username/profile/loading | 빠른 종료 | unnecessary call 방지 | #10 |
| 5~7 | profile.following 분기 | follow/unfollow 선택 | 응답으로 갱신된 profile 받음 | #7 |
| 8 | setProfile(updated) | 전체 객체 교체 | followers count, following 등 자동 갱신 | #6 |

---

### 5. 로딩/없음 분기

```typescript
if (loading) { return <div>...<LoadingState label="Loading profile..." size="lg" />...</div>; }
if (!profile) {
  return <div>...<EmptyState icon="👤" title="User not found." hint="..." />...</div>;
}
```

ArticlePage와 동일 패턴 — early return으로 트리 분기 간소화.

---

### 6. JSX — User Banner + Feed Toggle + Articles

```typescript
return (
  <div className="profile-page">
    {/* User Banner */}
    <div className={styles.userBanner}>
      <div className="container">
        <img className={styles.userImage} src={profile.image || DEFAULT_AVATAR} alt={profile.username} />
        <h4 className={styles.username}>{profile.username}</h4>
        {profile.bio && <p className={styles.userBio}>{profile.bio}</p>}
        {isOwnProfile ? (
          <Link to="/settings" className={styles.editSettingsBtn}>⚙ Edit Profile Settings</Link>
        ) : (
          isAuthenticated && (
            <button
              className={profile.following ? styles.unfollowBtn : styles.followBtn}
              onClick={handleFollowToggle}
              disabled={followLoading}
            >
              {profile.following ? `✓ Unfollow ${profile.username}` : `+ Follow ${profile.username}`}
            </button>
          )
        )}
      </div>
    </div>

    <div className="container page">
      <div className="row">
        <div className="col-md-10 offset-md-1">
          {/* Feed Tabs */}
          <nav className={styles.feedToggle} aria-label="Profile article views">
            <ul>
              <li>
                <Link to={`/profile/${username}`}
                      aria-current={activeTab === "my" ? "page" : undefined}
                      className={activeTab === "my" ? styles.tabItemActive : styles.tabItem}>
                  My Articles
                </Link>
              </li>
              <li>
                <Link to={`/profile/${username}/favorites`}
                      aria-current={activeTab === "favorited" ? "page" : undefined}
                      className={activeTab === "favorited" ? styles.tabItemActive : styles.tabItem}>
                  Favorited Articles
                </Link>
              </li>
            </ul>
          </nav>

          {/* Articles list — HomePage와 동일 패턴 */}
          {articlesLoading ? <LoadingState label="Loading articles..." />
            : articles.length === 0 ? <EmptyState icon="📰" title="..." hint="..." />
            : articles.map((article) => <ArticlePreview key={article.slug} article={article} />)
          }

          <Pagination totalPages={Math.ceil(articlesCount / ARTICLES_PER_PAGE)}
                      currentPage={currentPage} onPageChange={setCurrentPage} />
        </div>
      </div>
    </div>
  </div>
);
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 6 | `alt={profile.username}` | 의미 있는 alt | a11y — 카드의 빈 alt와 달리 여기는 사용자 식별이 의미 있음 | #14 |
| 9~22 | 본인 → Settings 링크, 타인 → Follow 버튼 | 권한 분기 | 비로그인은 follow 버튼 없음 (`isAuthenticated &&`) | #7 |
| 14~21 | follow vs unfollow 클래스/텍스트 분기 | 시각 표시 | 사용자가 현재 상태 알기 쉽게 | #14 |
| 31~38 | 2탭 Link 기반 | URL이 SoT | 탭 클릭 시 페이지 reload 없이 path만 변경 (react-router) | #6 |
| 34 | `aria-current={... ? "page" : undefined}` | 현재 탭 a11y 표시 | Pagination과 동일 패턴 | #14 |

---

### 💡 주니어 팁

- **URL이 상태**: `useState`로 activeTab 들지 않고 URL에서 derived. 새로고침/공유 안전. 백버튼도 자연스럽게 동작.
- **두 URL을 같은 컴포넌트로**: `/profile/:u`와 `/profile/:u/favorites`. 화면 구조가 90% 같으므로 분리할 가치 없음. URL → tab 매핑만 한 줄.
- **권한 분기 (`isOwnProfile`, `isAuthenticated`)**: UI 분기. 백엔드도 follow API 호출 시 인증 체크 필수 — 보안 경계가 아님.

### ❌ 흔한 실수

- 탭을 useState로 관리하면서 URL과 따로 두면 새로고침 시 잘못된 탭이 보임. URL이 SoT로 가는 게 정답.
- `useEffect([activeTab])`에서 `setCurrentPage(1)`이 두 번째 useEffect보다 *먼저* 호출되면 안 됨 — React는 deps 같으면 합쳐서 처리, 별 문제 없음. 하지만 useEffect 순서 의존은 코드 리뷰에서 자주 지적되는 부분.
