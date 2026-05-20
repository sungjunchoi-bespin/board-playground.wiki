# 🔬 frontend/src/types/css-modules.d.ts

## 🔬 frontend/src/types/css-modules.d.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/types/css-modules.d.ts`
> 리뷰 기준: #14 코딩 표준, #15 주석·문서화
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: TypeScript에게 `*.module.css` 파일을 import해도 된다고 알려주는 ambient declaration.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 빌드 도구(Vite) 가상 모듈에 대한 타입 보충. 런타임 코드 없음.
**L2 패키지에서**: `types/` 단 1개의 모듈 선언.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `**/*.module.css` | 타입 부여 대상 | 모든 컴포넌트 옆의 CSS Modules 파일 |
| `frontend/tsconfig.json` | include 대상 | `src` 폴더 안에 있어야 `.d.ts`가 인식됨 |

---

### 0. 모듈 본문

```typescript
declare module "*.module.css" {
  const classes: { readonly [key: string]: string };
  export default classes;
}
```

**설명**

| 줄 | 코드 | 의도 | 설명 | 리뷰 기준 |
|----|------|------|------|----------|
| 1 | `declare module "*.module.css"` | 와일드카드 패턴으로 모든 `.module.css` import에 타입 부여 | TS는 기본적으로 .ts/.tsx만 안다. 다른 확장자는 모르므로 declare로 명시. | #14 |
| 2 | `const classes: { readonly [key: string]: string }` | 어떤 클래스 이름을 string으로 접근 가능, 수정 불가 | Vite가 빌드 시 hash-suffix를 붙인 클래스명을 객체로 제공. readonly로 실수 방지. | #14 |
| 3 | `export default classes` | `import styles from "./x.module.css"` 형태로 가져올 수 있게 default export | named import(`{...}`) 대신 default를 쓰는 게 CSS Modules 컨벤션. | #14 |

---

### 💡 주니어 팁

`.d.ts` 파일은 *타입 힌트만* 만드는 파일. 빌드 산출물에 포함되지 않고, JS 코드도 만들지 않는다. **만약 IDE에서 `*.module.css` import가 빨간 줄로 표시된다면**, 이 파일이 `tsconfig.json`의 include 범위 안에 있는지 먼저 확인하라.
