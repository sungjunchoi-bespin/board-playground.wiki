# 🔬 frontend/src/components/header.tsx

## 🔬 frontend/src/components/header.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/header.tsx`
> 리뷰 기준: #6 설계, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 상단 네비게이션 바. 로그인 여부에 따라 메뉴를 분기 (Sign in/up vs New Article/Settings/Profile).

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 모든 페이지 위에 표시되는 글로벌 네비.
**L2 패키지에서**: `components/` 의 공용 UI 1개.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `app.tsx` | render | Routes 위에 배치 |
| `hooks/use-auth.ts` | useAuth | user / isAuthenticated 읽기 |

---

### 0. import

```typescript
import { Link, NavLink } from "react-router-dom";
import { useAuth } from "@/hooks/use-auth";
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 1 | Link vs NavLink | NavLink는 현재 경로와 일치 시 자동 active 클래스 부여 |
| 2 | useAuth | 로그인 상태 + 사용자 정보 읽기 |

---

### 1. `Header()` 컴포넌트

```typescript
function Header() {
  const { user, isAuthenticated } = useAuth();

  return (
    <nav className="navbar navbar-light" aria-label="Primary">
      <div className="container">
        <Link className="navbar-brand" to="/">conduit</Link>
        <ul className="nav navbar-nav pull-xs-right">
          <li className="nav-item">
            <NavLink className="nav-link" to="/" end>Home</NavLink>
          </li>
          {isAuthenticated ? (
            <>
              <li><NavLink to="/editor"><i className="ion-compose" aria-hidden="true" /> New Article</NavLink></li>
              <li><NavLink to="/settings"><i className="ion-gear-a" aria-hidden="true" /> Settings</NavLink></li>
              <li><NavLink to={`/profile/${user!.username}`}>
                {user!.image && <img src={user!.image} className="user-pic" alt="" />}
                {user!.username}
              </NavLink></li>
            </>
          ) : (
            <>
              <li><NavLink to="/login">Sign in</NavLink></li>
              <li><NavLink to="/register">Sign up</NavLink></li>
            </>
          )}
        </ul>
      </div>
    </nav>
  );
}

export default Header;
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 2 | `const { user, isAuthenticated } = useAuth()` | Context 소비 | Provider가 트리 위에 있어야 의미 있는 값 | #6 |
| 5 | `aria-label="Primary"` | a11y 랜드마크 | 스크린 리더가 nav를 "Primary navigation"으로 인식 | #14 |
| 7 | `<Link to="/">` | 단순 링크 (active 표시 불요) | Brand 로고 | #14 |
| 10 | `<NavLink to="/" end>` | `end` prop | 부분 경로 매칭 방지. `/`는 모든 경로의 prefix라서 `end` 없으면 항상 active 상태. | #6 |
| 12 | `isAuthenticated ? ... : ...` | 분기 렌더 | 로그인 메뉴 vs 비로그인 메뉴 | #6 |
| 14~22 | 인증 메뉴 3개 | New Article, Settings, Profile | `user!`는 isAuthenticated=true 보장 후 non-null assertion | #14 |
| 17 | `<img alt="">` 빈 alt | 장식 이미지 | 직접 옆에 username이 있어 중복 안내 회피 (스크린 리더가 이중으로 읽지 않음) | #14 |

---

### 💡 주니어 팁

- **NavLink vs Link**: 같은 url 비교에서 active 표시가 필요하면 NavLink. 그냥 이동만이면 Link. NavLink는 자동 className/aria-current 처리.
- **`end` prop**: `to="/"`처럼 짧은 경로에 active class를 다는 경우 거의 필수. 안 붙이면 다른 페이지에서도 Home이 active로 보임.
- **non-null assertion `user!`**: TypeScript에게 "여기서는 분명히 null 아님"을 보장. isAuthenticated가 user !== null이라 안전. 다른 곳에서 무분별 사용은 위험.

### ❌ 흔한 실수

- `aria-label`을 빠트리면 스크린 리더가 모든 nav 영역을 "navigation"으로만 인식. Primary/Footer 구분 안 됨.
