> **2026년 12월 21일, Anthropic이 Claude Opus 5.6과 Claude Sonnet 5.6을 공개했습니다. 가격은 5.5 세대와 같고, 지식 기준일은 2026년 10월로 앞당겨졌습니다.**

---

## 한눈에 보는 모델 표

| 항목 | Claude Fable 5.2 | Claude Opus 5.6 | Claude Sonnet 5.6 | Claude Haiku 5.5 |
| --- | --- | --- | --- | --- |
| 성격 | 가장 어려운 추론·장기 에이전트 작업 | 장기 실행 에이전트 코딩·지식 노동의 기본 | 속도와 지능의 균형 | 대량·저지연 작업 |
| 모델 ID | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| 입력 가격(100만 토큰) | 8달러 | 4달러 | 2달러 | 0.10달러부터 |
| 출력 가격 | 40달러 | 20달러 | 10달러 | 0.50달러부터 |
| 컨텍스트 | 100만 토큰 | 100만 토큰 | 100만 토큰 | 100만 토큰 |
| 최대 출력 | 128K | 128K | 128K | 128K |
| 사고(thinking) | 적응형, 항상 켜짐 | 적응형, 항상 켜짐 | 적응형, 항상 켜짐 | 적응형 |
| 기본 effort | high | medium | medium | medium |
| 지식 기준일 | 2026년 6월 | 2026년 10월 | 2026년 10월 | 2026년 6월 |
| 은퇴 예정 | 2027년 11월 9일 이른 시점 아님 | 2027년 12월 21일 이른 시점 아님 | 2027년 12월 21일 이른 시점 아님 | 2027년 10월 7일 이른 시점 아님 |

2026년 12월 26일 Claude Platform 모델 문서에 실린 현재 모델 네 가지입니다. Part 12의 표와 비교하면 달라진 것은 Opus와 Sonnet의 소수점 아래 숫자(5.5에서 5.6), 지식 기준일(6월에서 10월), 기본 effort(high에서 medium)입니다. 가격과 컨텍스트·최대 출력은 그대로입니다.

## Opus 5.6 — 무엇이 좋아졌나

Anthropic의 발표에 따르면 Opus 5.6은 Opus 5.5보다 더 꼼꼼합니다. 자료를 깊이 읽고 스스로 결과를 검증하는 데 시간을 더 씁니다. 특히 비전과 공간 인지가 좋아져 다음 작업에서 차이가 납니다.

- 시각화와 시뮬레이션을 만드는 일
- 프런트엔드 웹 작업
- 빽빽한 도표와 문서 읽기
- 3D 모델 만들기
- 스스로 이미지와 영상을 만드는 작업

Opus 5.5와 같은 가격(입력 4달러, 출력 20달러)에 제공됩니다. 오래 걸리는 에이전트 작업을 적은 지시로 굴려야 할 때 고르는 모델입니다.

## Sonnet 5.6 — 무료 플랜의 기본 모델

Sonnet 5.6은 고볼륨 작업에서 안정성이 좋아졌고, 일상 대화의 문장이 5.5보다 읽기 쉬워졌다는 평가를 받았습니다. Anthropic은 이 모델을 claude.ai 무료 플랜의 기본 모델로 바꿨습니다. 유료 플랜에서는 Opus 5.6과 나란히 제공됩니다.

정해진 사양의 버그 수정, 보고서 초안, 양식 채우기처럼 양이 많은 작업에서 Opus 가격의 절반으로 쓸 수 있는 선택지입니다.

## 바뀐 규칙 세 가지

### 1. 두 모델 모두 사고를 끌 수 없습니다

Opus 5.6과 Sonnet 5.6은 둘 다 적응형 사고가 항상 켜져 있습니다. 요청에서 사고를 끄거나 사고 토큰 예산을 지정하면 400 오류가 납니다. 사고의 양은 effort로만 조절합니다.

| effort | 언제 쓰나 |
| --- | --- |
| low | 빠른 응답이 필요한 단순 작업 |
| medium | 기본값. 대부분의 작업 |
| high | 어려운 코드·분석 |
| xhigh | high로 부족할 때 |
| max | 가장 어려운 문제 |

### 2. 기본 effort가 medium입니다

Sonnet 5.6의 기본 effort는 5.5의 high에서 medium으로 한 단계 내려갔습니다. Opus 5.6도 기본 effort가 medium입니다. 5.5에서 effort를 따로 정하지 않고 쓰던 코드라면 같은 결과가 나오지 않을 수 있습니다. 품질이 떨어졌다면 effort를 high로 올려 비교해 보세요.

### 3. Opus 5.6은 30일 데이터 보존이 필요합니다

Opus 5.6은 표준 API에서 30일 데이터 보존을 전제로 제공됩니다. 제로 데이터 보존(ZDR) 자격이 있는 조직이 아니면 이 기준을 맞출 수 없는 요청이 400 오류로 돌아옵니다. ZDR을 쓰거나 클라우드 플랫폼으로 부른다면 모델별 데이터 보존 요구사항을 먼저 확인하세요.

## 안전장치 — 막히는 범위와 막히지 않는 범위

Opus 5.6과 Sonnet 5.6에는 고위험 분야의 오용을 막는 안전장치가 붙어 있습니다. 생물학, 사이버보안, AI 연구의 좁은 영역(LLM 사전학습), 암호학이 대상입니다. 이런 요청은 자동으로 이전 모델로 넘어가거나 안내를 받습니다.

Anthropic은 일상적인 코딩과 머신러닝 응용은 이 안전장치의 대상이 아니라고 밝혔습니다. 보통 개발 작업을 하다가 막히는 일은 거의 없지만, 보안 검증 도구를 만들거나 LLM 학습 코드를 쓰는 일이라면 미리 알아 두는 편이 좋습니다.

## 정리

| 하고 싶은 것 | 선택 |
| --- | --- |
| 일상 코딩·디버깅 | Opus 5.6, effort medium에서 시작해 high까지 |
| 정해진 사양의 작은 수정 | Sonnet 5.6, effort medium |
| 분류·추출·라우팅 대량 처리 | Haiku 5.5 |
| 대규모 마이그레이션·아키텍처 | Fable 5.2, 또는 Opus 5.6의 xhigh·max |

---

### 참고한 공식 문서

- Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Anthropic — Models overview: https://platform.claude.com/docs/en/about-claude/models/overview
- Anthropic — Claude Opus 5.6 문서: https://platform.claude.com/docs/en/models/opus-5-6/overview
- Anthropic — Claude Sonnet 5.6 문서: https://platform.claude.com/docs/en/models/sonnet-5-6/overview
- Anthropic — Claude Platform release notes: https://platform.claude.com/docs/en/release-notes/overview
