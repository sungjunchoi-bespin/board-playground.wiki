# 🔬 frontend/src/api/tags.ts

## 🔬 frontend/src/api/tags.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/tags.ts`
> 리뷰 기준: #6 설계, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 백엔드에서 전체 태그 목록을 가져오는 단일 함수.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 백엔드 API 경계 계층.
**L2 패키지에서**: `api/` — Tag 도메인 (현재 read-only).

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/home-page.tsx` | 호출 | "Popular Tags" 사이드바에 표시 |
| `api/client.ts` | 사용 | apiClient를 통해 GET 요청 |

---

### 0. import + 타입

```typescript
import apiClient from "./client";

interface TagsResponse {
  tags: string[];
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 |
|----|------|------|------|
| 1 | `import apiClient from "./client"` | 공용 axios 인스턴스 사용 | JWT 인터셉터 자동 부착 |
| 3~5 | `interface TagsResponse { tags: string[] }` | API 응답 형태 명시 | 내부 사용 (export 안 함) — 응답을 unwrap한 후 사용자에겐 string[]만 노출 |

---

### 1. `getTagsApi(): Promise<string[]>`

```typescript
export async function getTagsApi(): Promise<string[]> {
  const { data } = await apiClient.get<TagsResponse>("/tags");
  return data.tags;
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | 함수 시그니처 — 인자 없음, `Promise<string[]>` 반환 | 호출자에게 "태그 이름 배열"만 노출 | wrapper 객체는 함수 내부에서 처리 | #9 |
| 2 | `apiClient.get<TagsResponse>("/tags")` | 백엔드 `/api/tags` 호출, 응답 타입 명시 | 제네릭으로 응답 타입 못박기 — 호출자가 타입 추론 받을 수 있음 | #14 |
| 3 | `return data.tags` | wrapper 벗기기 | `{tags: [...]}` → `[...]` | #14 |

---

### 💡 주니어 팁

- API의 응답 형태(`{tags: [...]}`)와 호출자가 원하는 형태(`string[]`)가 다를 때, **api/ 계층에서 unwrap**해주면 UI 코드가 깨끗해진다. UI는 `getTagsApi().then(setTags)` 한 줄로 끝.
- 함수명 끝에 `Api`를 붙이는 컨벤션 — UI 컴포넌트의 함수와 구분되어 grep으로 찾기 쉽다.
