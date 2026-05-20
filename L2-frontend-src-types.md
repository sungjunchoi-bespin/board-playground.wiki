# 📦 frontend/src/types

## 📦 frontend/src/types

> Section: RealWorld Conduit 클론 · Level: L2 · Modules
> 📂 경로: `frontend/src/types`
> 리뷰 기준: #6 설계 검토, #15 주석·문서화
> 📌 v1 · 2026-05-20

**L1에서의 위치**: TypeScript 모듈 declaration 모음. 빌드 도구(Vite)가 만든 가상 모듈(예: `*.module.css`)에 대한 타입을 알려주는 역할.

**한 줄 요약**: TypeScript에 "비-JS 파일도 import 가능하다"를 알려주는 ambient declaration.

**포함된 파일**

| 파일명 | 역할 |
|--------|------|
| `css-modules.d.ts` | `*.module.css` import 시 `{ readonly [key: string]: string }` 타입 반환 선언 |

**🔄 파일 간 호출 흐름**

```
[components/header.tsx 등]
  import styles from "./header.module.css";   ← TS는 .css 모듈을 모르므로 에러
        ↓
[types/css-modules.d.ts]
  declare module "*.module.css" { ... }       ← 패턴 매칭으로 모든 *.module.css에 타입 부여
        ↓
  styles.navbar → string                       ← TS가 OK 처리, 런타임에 Vite가 실제 hash-suffix 클래스명 주입
```

**🧩 디자인 패턴 설명**

| 패턴 | 적용 위치 | 주니어 설명 |
|------|-----------|------------|
| Ambient Module Declaration | `declare module "*.module.css" {...}` | `.d.ts` 파일은 런타임 코드를 만들지 않고 컴파일러에게만 타입 힌트를 준다. 와일드카드(`*`)로 패턴 일치 가능. |
| Readonly index signature | `{ readonly [key: string]: string }` | 어떤 키든 string으로 접근 가능하지만 수정은 금지. CSS Modules의 빌드 산출물 형태와 일치. |

**의존 관계**

- 사용처: TypeScript 컴파일러 (런타임 import 없음)
- `tsconfig.json`의 `include`가 본 디렉토리를 포함해야 작동
