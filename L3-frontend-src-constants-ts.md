# 🔬 frontend/src/constants.ts

## 🔬 frontend/src/constants.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/constants.ts`
> 리뷰 기준: #9 네이밍, #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 프로젝트 전역 상수. 현재는 사용자가 아바타 이미지를 설정하지 않았을 때 보여줄 기본 이미지 URL 1개.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 트리 어디서든 import 가능한 무상태 공용 상수 모듈.
**L2 패키지에서**: `frontend/src` 루트 — 어떤 도메인에도 속하지 않는 진정한 전역 값.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `components/article-preview.tsx` | import | 작성자 이미지 fallback |
| `pages/article-page.tsx` | import | 본문 작성자 + 댓글 작성자 이미지 fallback |
| `pages/profile-page.tsx` | import | 프로필 헤더 이미지 fallback |

---

### 0. 모듈 본문

```typescript
export const DEFAULT_AVATAR =
  "https://api.realworld.io/images/smiley-cyrus.jpeg";
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1~2 | `export const DEFAULT_AVATAR = "..."` | 사용자 image 필드가 null/빈 문자열일 때 보여줄 기본 이미지 | RealWorld API 데모 도메인의 무료 아바타. 빌드 시 그대로 묶이는 정적 URL. | #9 네이밍 |

---

### 💡 주니어 팁

상수는 한 곳에 모아두면 좋다. URL을 여러 파일에 흩뿌리면 나중에 도메인이 바뀔 때 grep으로 못 찾을 수 있다. `DEFAULT_AVATAR` 한 군데만 고치면 모든 fallback이 자동 갱신된다.
