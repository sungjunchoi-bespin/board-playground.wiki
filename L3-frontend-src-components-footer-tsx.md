# 🔬 frontend/src/components/footer.tsx

## 🔬 frontend/src/components/footer.tsx

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/components/footer.tsx`
> 리뷰 기준: #14 코딩 표준
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 정적 푸터. brand logo + Thinkster 출처 + MIT 라이선스 안내.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 모든 페이지 아래에 표시되는 글로벌 푸터.
**L2 패키지에서**: `components/` 의 공용 UI 1개.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `app.tsx` | render | Routes 아래에 배치 |

---

### 0. import + 본문

```typescript
import { Link } from "react-router-dom";

function Footer() {
  return (
    <footer>
      <div className="container">
        <Link to="/" className="logo-font">conduit</Link>
        <span className="attribution">
          An interactive learning project from{" "}
          <a href="https://thinkster.io">Thinkster</a>. Code &amp; design
          licensed under MIT.
        </span>
      </div>
    </footer>
  );
}

export default Footer;
```

**설명**

| 줄 | 코드 | 의도 | 설명 |
|----|------|------|------|
| 1 | `Link` (react-router-dom) | 내부 라우팅 — `<a href="/">` 대신 사용 | full reload 방지 |
| 5 | `<footer>` 시맨틱 태그 | a11y 랜드마크 | 스크린 리더가 footer로 인식 |
| 8 | `<a href="https://thinkster.io">` | 외부 링크는 일반 `<a>` | react-router의 Link는 내부 경로용 |
| 9 | `&amp;` HTML entity | & 문자를 안전하게 표시 | JSX에서 `&`만 쓰면 일부 환경에서 경고 |

---

### 💡 주니어 팁

- **외부 링크는 `<a>`, 내부 링크는 `<Link>`**: react-router의 `<Link>`는 SPA navigation, `<a>`는 full reload. 외부 사이트에 `<Link>` 쓰면 라우터가 path를 찾지 못해 깨질 수 있음.
- **`{" "}` 공백 보존 트릭**: JSX는 줄바꿈 사이의 공백을 무시할 수 있음. 명시적으로 공백을 넣고 싶으면 `{" "}` 사용.
- **외부 링크에 `rel="noopener noreferrer"`를 추가하면 더 안전**: 새 탭이 부모 window 객체 접근하는 보안 위험 차단. 본 파일은 빠져 있어 후속 개선 항목.
