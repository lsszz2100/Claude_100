## 업데이트 1. Claude 5.5 세대 — 무엇이 달라졌나

> **2026년 11월 현재 Anthropic이 일반 공개한 모델은 네 가지입니다.**

---

## 한눈에 보는 모델 표

| 항목 | Claude Fable 5.2 | Claude Opus 5.5 | Claude Sonnet 5.5 | Claude Haiku 5.5 |
| --- | --- | --- | --- | --- |
| 성격 | 가장 어려운 추론·장기 에이전트 작업 | 일상적인 에이전트 코딩·지식 노동의 기본 | 속도와 지능의 균형 | 대량·저지연 작업 |
| 입력 가격(100만 토큰) | 8달러 | 4달러 | 2달러 | 0.10달러(10만 토큰 이하) |
| 출력 가격 | 40달러 | 20달러 | 10달러 | 0.50달러(10만 토큰 이하) |
| 컨텍스트 | 100만 토큰 | 100만 토큰 | 100만 토큰 | 100만 토큰 |
| 최대 출력 | 128K | 128K | 128K | 128K |
| 사고(thinking) | 적응형, 항상 켜짐 | 적응형, 항상 켜짐 | 적응형 | 적응형 |
| 기본 effort | high | medium | high(Claude Code에서는 medium) | medium |
| 지식 기준일 | 2026년 6월 | 2026년 6월 | 2026년 6월 | 2026년 6월 |

모든 모델이 텍스트와 이미지 입력, 도구 사용, 다국어를 지원합니다.

> **참고 — Mythos 5.2(제한 공개)**
> 공식 모델 표에는 위 네 모델과 별도로 `Claude Mythos 5.2`가 "제한 공개(limited availability)"로 적혀 있습니다. 가격은 Fable 5.2와 같고(입력 8달러·출력 40달러), 보안 검증 프로그램(Cyber Verification Program 등)을 통과한 조직만 신청할 수 있어 일반 독자는 만날 일이 거의 없습니다. 목록에 보이지 않는다고 잘못된 것이 아닙니다.

## 3가지 큰 변화

### 1. 컨텍스트가 기본 100만 토큰

네 모델 모두 100만 토큰 컨텍스트입니다. 예전에는 `[1m]` 별칭으로 따로 켜야 했지만, 이제 Sonnet 5.5와 Opus 5.5는 기본 창이 100만입니다. 긴 코드베이스나 긴 문서를 나눠 넣는 작업이 줄었습니다.

### 2. 사고(thinking)가 기본값

Fable 5.2와 Opus 5.5는 적응형 사고가 **항상 켜져** 있습니다. Haiku 5.5는 API에서 끌 수 있습니다. 그래서 "생각하게 하려면 프롬프트에 유도 문장을 넣는다"는 예전 습관은 이제 모델에 따라 효과가 다릅니다. 사고를 늘리고 싶으면 프롬프트보다 **effort를 올리는 쪽**이 정석입니다.

### 3. effort가 새 조절 손잡이

effort는 low, medium, high, 그리고 그 위 단계로 나뉩니다. 모델을 키우는 것보다 effort를 한 단계 올리는 편이 비용 대비 효과가 좋을 때가 많습니다. 반대로, high 위로 더 올리면 모델을 키우는 것과 비용이 비슷해지므로, 그 지점에서는 "다음 모델을 낮은 effort로" 비교하는 편이 낫습니다.

## Fable 5.2는 어떤 모델인가

- 가장 어려운 기술 프로젝트(대규모 리팩터링, 마이그레이션, 아키텍처 설계)
- 여러 서브에이전트를 이끄는 장기 실행
- 깊은 리서치, 과학·금융 분석

Opus 5.5를 high effort로 써도 부족할 때 올리는 카드입니다. 일상 작업에 쓰면 비용이 두 배가 됩니다.

## Opus 5.5가 기본인 이유

Anthropic은 Opus 5.5를 "대부분의 작업에서 시작점"으로 권합니다. Claude Code의 기본 모델이고, Pro·Max·Ultra·Team 플랜에서도 기본값입니다. Fable의 절반 가격으로 일상 코딩과 지식 노동을 처리할 수 있기 때문입니다.

## 정리

| 하고 싶은 것 | 선택 |
| --- | --- |
| 일상 코딩·디버깅 | Opus 5.5, effort medium → high |
| 정해진 사양의 작은 수정 | Sonnet 5.5, effort medium |
| 분류·추출·라우팅 대량 처리 | Haiku 5.5 |
| 대규모 마이그레이션·아키텍처 | Fable 5.2 |

---

### 참고한 공식 문서

- Anthropic — Models overview: https://platform.claude.com/docs/en/models/overview
- Anthropic — 모델 소식(Sonnet 5.5 등): https://www.anthropic.com/news/models
- Anthropic — List prices (2026-11-09): https://assets.claude.com/a04aca860a54b7323e33f449706e9b43680e1346.pdf
- claude.dev Blog — Which Claude model should you build with (2026-11-09): https://claude.dev/blog/which-claude-model-should-you-build-with/
