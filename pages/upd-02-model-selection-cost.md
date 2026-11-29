## 업데이트 2. 모델 선택과 비용 최적화 — 2026년 11월 기준

> **비용을 줄이는 첫 번째 손잡이는 모델이 아니라 effort입니다.**

---

## 작업별 출발점

공식 가이드가 제시하는 출발점을 그대로 옮기면 다음과 같습니다.

| 작업 | 시작 모델 | 시작 effort | 이유 |
| --- | --- | --- | --- |
| 일상 엔지니어링·디버깅, 여러 PR에 걸친 기능 | Opus 5.5 | medium → high | 비용과 성능의 균형 |
| 분류·라우팅·태깅·대량 추출 | Haiku 5.5 | medium | 가장 낮은 비용·지연 |
| 파일 검색·로그 읽기·요약 서브에이전트 | Haiku 5.5 또는 Sonnet 5.5 | 기본값 | 틀려도 발견이 쉬움 |
| 대화형 채팅 | Sonnet 5.5 | low 또는 medium | 빠른 응답 |
| 사양이 명확한 코딩 | Sonnet 5.5 | medium, 어려우면 high | Opus의 절반 가격 |
| 문서·슬라이드·스프레드시트 | Sonnet 5.5 | high | 디자인 감각과 반복 속도 |
| 컴퓨터 사용·비전 중심 | Opus 5.5 | medium | 긴 에이전틱 루프 |
| 대규모 리팩터링·아키텍처 | Fable 5.2 | medium → high | 가장 어려운 기술 작업 |
| 확신이 없을 때 | Opus 5.5 | medium | 기본값 |

## 비용을 줄이는 순서

1. **effort를 한 단계 내린다** — 결과가 충분하면 그대로 씁니다.
2. **모델을 한 단계 내린다** — Sonnet으로 되는 일에 Opus를 쓰지 않습니다.
3. **프롬프트 캐시를 활용한다** — 반복되는 시스템 프롬프트와 문서는 캐시 읽기 단가가 훨씬 쌉니다.
4. **출력 토큰을 줄인다** — 형식을 지정하고, "설명 없이 결과만"을 명시합니다.
5. **서브에이전트에 작은 모델을 붙인다** — 탐색·요약은 Haiku로 충분합니다.

## 실전 계산 예시

하루에 다음 작업을 한다고 가정합니다.

| 작업 | 호출 수 | 평균 입출력 | 모델 |
| --- | --- | --- | --- |
| 코드 수정 | 20 | 입력 20K, 출력 2K | Opus 5.5 |
| 파일 탐색 서브에이전트 | 60 | 입력 8K, 출력 500 | Haiku 5.5 |
| 문서 요약 | 10 | 입력 30K, 출력 1K | Sonnet 5.5 |

대략의 감각은 이렇습니다. Opus 호출이 비용의 대부분을 차지하고, Haiku 서브에이전트는 전체의 몇 퍼센트 수준입니다. 즉 **비용을 줄이려면 메인 루프의 모델과 effort를 먼저 보세요.** 서브에이전트를 아무리 줄여도 체감 변화가 작습니다.

## effort를 올릴까, 모델을 올릴까

- 결과가 "거의 맞는데 놓치는 게 있다" → effort를 올립니다.
- 결과가 "아예 방향이 다르다" → 모델을 올립니다.
- high 위로 더 올려도 비슷하다 → 다음 모델을 낮은 effort로 시험합니다.

effort를 올리면 지연이 늘어납니다. 대화형 작업에서는 체감이 크므로, 백그라운드 작업에만 높은 effort를 쓰는 편이 좋습니다.

## 캐시를 쓰는 습관

Anthropic은 반복되는 접두사를 캐시합니다. 시스템 프롬프트, 프로젝트 규칙(CLAUDE.md), 참고 문서를 **앞쪽에 고정**하고 대화만 뒤에 붙이면 캐시 읽기 단가로 처리됩니다. 반대로 매번 앞부분을 바꾸면 캐시가 매번 새로 쓰입니다.

## 정리

- 시작은 Opus 5.5 medium
- 작은 일은 Sonnet 5.5, 대량은 Haiku 5.5
- 가장 어려운 일만 Fable 5.2
- 줄일 때는 effort → 모델 → 캐시 → 출력 길이 순서

---

### 참고한 공식 문서

- claude.dev Blog — Which Claude model should you build with (작업별 표·effort 조언): https://claude.dev/blog/which-claude-model-should-you-build-with/
- Anthropic — Models overview(가격·컨텍스트): https://platform.claude.com/docs/en/models/overview
- Claude Code Docs — Model configuration(effort·별칭): https://code.claude.com/docs/en/model-config
