# 📦 frontend/src/components/state

## 📦 frontend/src/components/state

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/components/state`
> 리뷰 기준: #6 설계 검토, #8 복잡성, #9 네이밍
> 📌 v1 · 2026-05-20

**L1에서의 위치**: 모든 페이지에서 공통으로 쓰는 **로딩/에러/빈 상태** 3종 컴포넌트. 페이지 코드를 단순하게 유지하는 핵심 추상화.

**한 줄 요약**: 비동기 데이터 로딩의 3가지 상태(loading/error/empty)를 표시하는 공용 컴포넌트.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `loading-state.tsx` | 로딩 스피너 + 라벨 (size: sm/md/lg) |
| `error-state.tsx` | 에러 메시지 목록 (Conduit 스타일 빨강 박스) |
| `empty-state.tsx` | 빈 결과 메시지 (아이콘 + 제목 + 힌트 + 액션 슬롯) |

**🔄 파일 간 호출 흐름**

```
[pages/home-page.tsx]
  if (loading)        → <LoadingState label="Loading articles..." />
  if (errors.length)  → <ErrorState errors={errors} />
  if (articles == 0)  → <EmptyState icon="📰" title="..." hint="..." />
  else                → 정상 렌더
```

3개 컴포넌트는 모두 `state.module.css`를 공유한다 (한 곳에 스피너·에러박스·빈 상태 스타일이 모여 있음).

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Conditional Render Triplet | loading → error → empty → data | 비동기 페이지의 표준 4단 분기. 페이지마다 if-else를 새로 작성하지 않도록 컴포넌트로 추상화. |
| Accessibility 내장 | `role="alert"` (error), `role="status" aria-live="polite"` (loading) | 스크린 리더가 변경을 자동 안내. 별도 a11y 신경 안 써도 기본 충족. |
| Test Hook | `data-testid="loading-state"` 등 | e2e 테스트(Playwright)에서 상태 컴포넌트를 안정적으로 selector로 잡기 위함. |

**의존 관계**

- 상위 사용처: `pages/*` 대부분, 일부 component (favorite-button은 직접 사용 안 함)
- 사용하는 외부: 없음 (순수 props 기반)
- CSS: `state.module.css` 공통 사용
