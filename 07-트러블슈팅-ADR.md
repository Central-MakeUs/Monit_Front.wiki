<div align="center">

# 🧯 트러블슈팅 & ADR

**이슈 기록 방식과 기술적 의사결정을 정리합니다**

</div>

---

## 📋 이슈 기록 방식

트러블슈팅 이슈는 아래 형식으로 기록합니다:

| 단계 | 설명 |
|:----:|------|
| 🔍 **증상** | 무엇이 어떻게 잘못되었는가 |
| 🎯 **원인** | 왜 발생했는가 (근본 원인) |
| ✅ **해결** | 어떻게 수정했는가 |
| 🛡️ **재발 방지** | 같은 문제가 반복되지 않도록 한 조치 |

---

## 🔥 주요 트러블슈팅 기록

### 1. Emotion → Vanilla Extract 전환

<table>
  <tr>
    <td width="15%" align="center">🔍</td>
    <td><b>증상</b></td>
    <td>Next.js 13+ App Router에서 Emotion 스타일이 서버 컴포넌트와 호환되지 않음</td>
  </tr>
  <tr>
    <td align="center">🎯</td>
    <td><b>원인</b></td>
    <td>런타임 CSS-in-JS의 근본적 한계 — 서버 컴포넌트에서 런타임 주입 불가</td>
  </tr>
  <tr>
    <td align="center">✅</td>
    <td><b>해결</b></td>
    <td>Vanilla Extract (빌드 타임 CSS)로 전환 → <a href="https://github.com/Central-MakeUs/Nitrogen_Front/pull/4">PR #4</a></td>
  </tr>
  <tr>
    <td align="center">🛡️</td>
    <td><b>재발 방지</b></td>
    <td>새 스타일링 도구 도입 시 SSR 호환성 우선 검증</td>
  </tr>
</table>

### 2. Turbopack + Vanilla Extract 비호환

<table>
  <tr>
    <td width="15%" align="center">🔍</td>
    <td><b>증상</b></td>
    <td>Next.js 16 기본 Turbopack 모드에서 vanilla-extract 스타일 미적용</td>
  </tr>
  <tr>
    <td align="center">🎯</td>
    <td><b>원인</b></td>
    <td>Turbopack의 vanilla-extract 플러그인 미지원</td>
  </tr>
  <tr>
    <td align="center">✅</td>
    <td><b>해결</b></td>
    <td><code>--webpack</code> 플래그로 webpack 모드 사용</td>
  </tr>
  <tr>
    <td align="center">🛡️</td>
    <td><b>재발 방지</b></td>
    <td>Turbopack 공식 지원 시 전환 예정, 정기적 호환성 확인</td>
  </tr>
</table>

---

## 📝 ADR (Architecture Decision Record)

기술적 의사결정은 아래 템플릿으로 기록합니다:

<details>
<summary>📄 <b>ADR 템플릿</b></summary>

```markdown
### ADR-{번호}: {제목}

**상태**: 🟡 제안 | 🟢 승인 | 🔴 폐기 | 🔵 대체됨

**문제**
- 어떤 문제를 해결해야 하는가?

**선택지**
1. 선택지 A: 설명
2. 선택지 B: 설명
3. 선택지 C: 설명

**결정**
- 선택한 옵션과 이유

**근거**
- 왜 이 선택이 최선인가

**트레이드오프**
- 이 결정의 장단점

**후속 과제**
- 결정 이후 해야 할 일
```

</details>

---

<div align="center">

[⬅️ 배포/운영](06-배포-운영) · [회고 ➡️](08-회고)

</div>
