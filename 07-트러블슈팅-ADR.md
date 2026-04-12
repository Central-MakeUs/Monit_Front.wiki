## 🧯 7. 트러블슈팅 & ADR

### 7.1 이슈 기록 방식

트러블슈팅 이슈는 아래 형식으로 기록합니다:

| 항목 | 설명 |
|------|------|
| **증상** | 무엇이 어떻게 잘못되었는가 |
| **원인** | 왜 발생했는가 (근본 원인) |
| **해결** | 어떻게 수정했는가 (코드/설정 변경 사항) |
| **재발 방지** | 같은 문제가 반복되지 않도록 한 조치 |

### 7.2 주요 트러블슈팅 기록

#### Emotion → Vanilla Extract 전환

- **증상**: Next.js 13+ App Router에서 Emotion 스타일이 서버 컴포넌트와 호환되지 않음
- **원인**: 런타임 CSS-in-JS의 근본적 한계 (서버 컴포넌트에서 런타임 주입 불가)
- **해결**: Vanilla Extract (빌드 타임 CSS)로 전환 ([PR #4](https://github.com/Central-MakeUs/Nitrogen_Front/pull/4))
- **재발 방지**: 새 스타일링 도구 도입 시 SSR 호환성 우선 검증

#### Turbopack + Vanilla Extract 비호환

- **증상**: Next.js 16 기본 Turbopack 모드에서 vanilla-extract 스타일 미적용
- **원인**: Turbopack의 vanilla-extract 플러그인 미지원
- **해결**: `--webpack` 플래그로 webpack 모드 사용
- **재발 방지**: Turbopack 공식 지원 시 전환 예정, 정기적으로 호환성 확인

### 7.3 ADR 템플릿

기술적 의사결정은 ADR(Architecture Decision Record) 형식으로 기록합니다:

```markdown
### ADR-{번호}: {제목}

**상태**: 제안 | 승인 | 폐기 | 대체됨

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
