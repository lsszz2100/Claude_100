## 업데이트 4. 모델 별칭과 버전 요구사항

> **`--model sonnet`이 가리키는 모델이 바뀌었습니다. 스크립트에 모델명을 직접 쓰는 습관을 점검하세요.**

---

## 별칭 표

| 별칭 | 동작 |
| --- | --- |
| `default` | 계정 런타임 기본값으로 되돌림(별칭 자체는 아님) |
| `best` | `opus`와 같은 모델 |
| `fable` | 가장 어려운 장기 작업용 모델 |
| `sonnet` | 일상 코딩용 최신 Sonnet |
| `opus` | 복잡한 추론용 최신 Opus |
| `haiku` | 빠르고 저렴한 모델 |
| `sonnet[1m]` | Sonnet 100만 토큰 창 (이미 100만인 경우 효과 없음) |
| `opus[1m]` | Opus 100만 토큰 창 (이미 100만인 경우 효과 없음) |
| `opusplan` | 계획 단계는 opus, 실행 단계는 sonnet |

## 제공자별로 별칭이 가리키는 모델

같은 `opus`라도 어디서 부르느냐에 따라 버전이 다를 수 있습니다.

| 제공자 | opus | sonnet | haiku |
| --- | --- | --- | --- |
| Anthropic API | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| Claude Platform on AWS | Opus 5.5 | Sonnet 4.6 | Haiku 4.5 |
| Claude Models on Google Cloud | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |
| Amazon Bedrock | Opus 5.5 | Sonnet 4.5 | Haiku 4.5 |
| Mantle 단독 | Opus 5.5 | Sonnet 5 | Haiku 4.5 |
| Google Cloud Agent Platform, Microsoft Foundry | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |

다른 모델을 쓰려면 전체 모델명(`claude-opus-5-5`)을 직접 지정하거나 `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` 환경 변수를 설정합니다.

## 버전 요구사항

| 모델 | 필요한 Claude Code 버전 |
| --- | --- |
| Opus 5.5 | v2.1.280 이상 |
| Sonnet 5.5 | v2.1.284 이상 |
| Haiku 5.5 | v2.1.293 이상 |

구버전에서 새 모델을 요청하면 실패합니다. `claude update`로 먼저 올리세요.

## 실무 권고

- **별칭을 쓸 것인가, 고정할 것인가** — 개인 작업은 별칭이 편하고, 자동화 스크립트·CI는 전체 모델명으로 고정하는 편이 재현성에 좋습니다.
- **비용 사고 방지** — `best`는 `opus`와 같습니다. "최고로 해줘"라는 의미로 쓰지 마세요.
- **팀 문서에 버전 명시** — "Sonnet 이상"이 아니라 "claude-sonnet-5-5 이상"처럼 적습니다.

## 정리

- 별칭은 제공자마다 다른 모델을 가리킬 수 있음
- 자동화는 전체 모델명으로 고정
- 새 모델은 Claude Code 버전 요구사항 확인 후 사용

---

### 참고한 공식 문서

- Claude Code Docs — Model configuration(별칭·제공자별 표·버전 요구사항): https://code.claude.com/docs/en/model-config
- Claude Code Docs — Changelog: https://code.claude.com/docs/en/changelog
- Anthropic — Models overview: https://platform.claude.com/docs/en/models/overview
