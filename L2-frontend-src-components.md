# 📦 frontend/src/components

## 📦 frontend/src/components

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/components`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: 여러 페이지에서 재사용되는 UI 조각. `pages/`는 이 컴포넌트들을 조합하여 화면을 구성한다.

**한 줄 요약**: 재사용 가능한 UI 컴포넌트 (네비/푸터/리스트 카드/액션 버튼/페이지네이션) + 상태 표시 컴포넌트는 `state/` 하위로 분리.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `header.tsx` | 상단 네비게이션. 로그인 상태에 따라 메뉴 분기 (Sign in/up vs New Article/Settings/Profile) |
| `footer.tsx` | 하단 푸터. 정적 콘텐츠. |
| `article-preview.tsx` | Article 목록 카드. HomePage·ProfilePage에서 사용. |
| `favorite-button.tsx` | ♥ 토글 버튼. Optimistic update + 미로그인 시 /login으로 이동. |
| `pagination.tsx` | 페이지 번호 버튼. HomePage·ProfilePage에서 사용. |
| `state/` | Loading/Error/Empty 3종 컴포넌트 (별도 L2 페이지) |

**🔄 파일 간 호출 흐름**

```
[pages/home-page.tsx]
  ├─ <ArticlePreview /> (목록 카드)
  │    └─ <FavoriteButton /> (카드 내 ♥)
  ├─ <Pagination />
  ├─ <LoadingState /> / <EmptyState /> (state/ 하위)
  └─ ...

[pages/article-page.tsx]
  └─ <FavoriteButton size="lg" /> (큰 버전)
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Controlled Component | `<Pagination onPageChange={setCurrentPage} />` | 부모가 상태를 들고, 자식은 props로 받아 표시 + 변경 시 콜백 호출. 단방향 데이터 흐름의 전형. |
| Optimistic Update | `favorite-button.tsx` | 서버 응답 전에 UI를 즉시 갱신 → 사용자 인지 지연 감소. 실패 시 try/catch로 롤백. |
| Slot/Composition | `<EmptyState action={<Link to="/">...</Link>} />` | ReactNode를 props로 받아 자유롭게 합성. 컴포넌트를 재사용하면서도 화면별 액션 버튼을 다르게 구성 가능. |
| CSS Modules per Component | `article-preview.module.css`, `favorite-button.module.css` 등 | 각 컴포넌트가 자기 스타일 파일을 가짐. 클래스명이 빌드 시 hash-suffix로 격리되어 글로벌 충돌 없음. |

**의존 관계**

- 상위 사용처: `pages/*`
- 사용하는 내부: `@/api/articles`, `@/hooks/use-auth`, `@/constants`, `@/utils/date`
- 사용하는 외부: `react-router-dom` (`Link`/`useNavigate`)
