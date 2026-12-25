> **모델 ID만 바꿔 넣으면 5.5에서 돌던 요청이 5.6에서 400 오류를 낼 수 있습니다. 옮기기 전에 아래 목록을 확인하세요.**

---

## 1. 모델 ID 바꾸기

| 플랫폼 | Claude Opus 5.6 | Claude Sonnet 5.6 |
| --- | --- | --- |
| Claude API | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Amazon Bedrock | `global.anthropic.claude-opus-5-6` | `global.anthropic.claude-sonnet-5-6` |
| Claude Platform on AWS | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Google Cloud(Anthropic 관리) | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Google Cloud(Google 관리) | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Microsoft Foundry | `claude-opus-5-6` | `claude-sonnet-5-6` |

5.6의 모델 ID는 날짜 접미사가 없는 고정 ID이고 따로 별칭이 없습니다. SDK 상수를 쓰는 코드는 SDK를 최신으로 올려야 새 상수가 생깁니다. SDK의 주 버전이 바뀌었다면 API 버전 헤더도 `2026-10-21`로 맞춥니다.

## 2. 5.6이 거부하는 요청

아래 항목 중 하나라도 어기면 400 오류가 납니다.

| 항목 | 5.6에서 해야 할 일 |
| --- | --- |
| 사고 설정 | `thinking`을 빼거나 `adaptive`로 둡니다. 끄기(disabled)와 예산(budget_tokens)은 거부됩니다 |
| 사고를 더 줄이기 | effort를 low로 내립니다 |
| 이전 턴 수정 | 사고 블록을 다시 보낼 때 그 앞의 대화를 그대로 둡니다 |
| 도구 선택 | `tool_choice`는 `auto` 또는 `none`만 씁니다. 강제 호출은 프롬프트로 요청합니다 |
| 샘플링 값 | `temperature`, `top_p`, `top_k`를 보내지 않습니다 |
| 프리필 | `messages`의 마지막을 어시스턴트 턴으로 채워 넣지 않습니다 |
| 컴퓨터 사용 도구 | 이전 도구 버전 대신 `computer_toolset_20260801` 선언을 씁니다 |
| 데이터 보존(Opus 5.6) | 30일 보존 요구를 맞춥니다. ZDR 자격 조직은 예외입니다 |

## 3. 요청은 성공하는데 결과가 달라지는 것

오류 없이 지나가도 아래 변화는 결과를 바꿀 수 있습니다.

- 기본 effort가 medium으로 내려갔습니다. 5.5에서 effort를 비워 두고 high를 기대했다면 `output_config.effort`를 `high`로 적어 이전 수준을 유지합니다.
- 사고 요약이 추론이 끝난 뒤에 도착합니다. 실시간으로 사고 요약을 화면에 흘리던 코드라면 별도의 진행 표시를 하나 더 두세요.
- 구조화 출력이 스키마 일치를 더 이상 보장하지 않습니다. 드물게 정지 사유 `schema_enforcement_failed`로 응답이 끝납니다. 이 정지 사유를 처리하도록 코드를 고치고 SDK를 업데이트합니다.
- 100만 토큰 컨텍스트에 beta 헤더가 필요 없습니다. 5.6용으로 보내던 베타 헤더는 지웁니다.
- `max_tokens`에 사고 토큰이 포함됩니다. 에이전트 코딩은 128,000, 그 밖의 작업은 xhigh·max effort에서 64,000부터 시작합니다. 이 값에서는 스트리밍을 켭니다.

## 4. 최소 요청 예시

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    messages=[
        {"role": "user", "content": "이 저장소의 테스트가 느린 원인을 찾아 고쳐 줘."}
    ],
    output_config={"effort": "medium"},
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

5.5에서 `thinking={"type": "disabled"}`를 쓰던 코드는 아래 세 줄로 바꿉니다.

- `thinking`을 아예 빼거나 `{"type": "adaptive"}`로 둡니다.
- `output_config={"effort": "low"}`로 사고의 양을 줄입니다.
- `max_tokens`를 넉넉히 잡아 응답이 잘리지 않게 합니다.

## 5. 옮기기 전 체크리스트

| 순서 | 확인 |
| --- | --- |
| 1 | 모델 ID를 5.6으로 바꿨나 |
| 2 | `thinking` 끄기·예산 지정·`temperature`·`top_p`·`top_k`·프리필이 남아 있나 |
| 3 | `tool_choice`에 `any`나 `tool`을 쓰는 코드가 있나 |
| 4 | 기본 effort가 medium으로 내려간 것을 감안해 `high`를 명시했나 |
| 5 | `schema_enforcement_failed` 정지 사유를 처리했나 |
| 6 | 사고 요약 표시가 추론이 끝난 뒤에 오는 것에 맞춰져 있나 |
| 7 | Opus 5.6의 30일 데이터 보존 요구를 맞췄나 |

---

### 참고한 공식 문서

- Claude Opus 5.6 마이그레이션 가이드: https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- Claude Sonnet 5.6 마이그레이션 가이드: https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide
- Thinking 설정 레퍼런스: https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration
- Effort 문서: https://platform.claude.com/docs/en/build-with-claude/effort
- 구조화 출력 문제 해결(schema_enforcement_failed): https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting
