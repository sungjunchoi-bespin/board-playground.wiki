# 📦 frontend/src/utils

## 📦 frontend/src/utils

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/utils`
> 리뷰 기준: #6 설계 검토, #9 네이밍, #10 오류 처리
> 📌 v1 · 2026-05-20

**L1에서의 위치**: 도메인에 종속되지 않는 순수 함수 모음. 어디서든 import해도 부작용 없음.

**한 줄 요약**: 날짜 포맷 (`formatArticleDate`) + axios 에러 → string[] 변환 (`parseApiErrors`) 2개 헬퍼.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `date.ts` | ISO 문자열 → "May 20, 2026" 형식의 영문 날짜 포맷팅 |
| `errors.ts` | axios 에러를 사람이 읽을 수 있는 메시지 배열로 변환 (RealWorld API의 `{errors: {field: [...]}}` 형식 지원) |

**🔄 파일 간 호출 흐름**

```
[components/article-preview.tsx]
  <time dateTime={article.createdAt}>{formatArticleDate(article.createdAt)}</time>

[pages/login-page.tsx 등]
  } catch (err) {
    setErrors(parseApiErrors(err));   ← axios 에러를 ErrorState에 넘길 수 있는 형태로 변환
  }
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Pure Function | 두 파일 모두 부작용 없음 | 입력만으로 출력이 결정됨. 테스트와 재사용이 쉬움. |
| Type Guard | `axios.isAxiosError(err)`, `err instanceof Error` | unknown 타입을 좁혀가며 안전하게 속성 접근. TypeScript의 narrowing 활용. |
| Defensive Fallback | `errors.ts` 3단 분기: AxiosError → Error → "unexpected" | 어떤 형태의 에러가 와도 빈 배열을 반환하지 않고 적어도 1개 메시지 보장. UI가 "에러가 났는지 안 났는지" 헷갈리지 않음. |
| Locale-aware Date | `toLocaleDateString("en-US", {...})` | 영문 표시 강제. 사용자 OS locale에 따라 형식이 바뀌지 않음. |

**의존 관계**

- 사용하는 외부: `axios` (errors.ts에서 type guard 용도로만)
- 사용처: 거의 모든 `pages/*` (errors), `components/article-preview.tsx`·`pages/article-page.tsx` (date)
