## 업데이트 5. 공식 프롬프팅 가이드 요약 — Anthropic 문서 기준

> **이 책의 12~20번 글을 쓴 뒤 공식 문서가 정리한 원칙과 대조해 봅니다.**

---

## 프롬프트를 쓰기 전에 필요한 세 가지

Anthropic의 프롬프트 엔지니어링 개요는 시작 전에 다음을 갖추라고 말합니다.

1. 성공 기준을 명확히 정의했는가
2. 그 기준으로 시험할 방법이 있는가
3. 개선할 초안 프롬프트가 있는가

이 세 개가 없으면 프롬프트를 고치는 일이 감으로 흐릅니다. 11번 글(좋은 질문과 나쁜 질문)에서 말한 "무엇이 좋은 결과인지 먼저 정한다"와 같은 이야기입니다.

## 문서가 안내하는 순서

- 모든 기법(명확성, 예시, XML 구조, 역할, 사고, 프롬프트 체이닝)은 **Prompting best practices** 문서에 모여 있습니다.
- 모델별 조정은 그 문서의 최신 버전을 기준으로 봅니다.
- 프롬프트로 해결되지 않는 문제(지연, 비용)는 모델을 바꾸는 쪽이 빠를 수 있습니다.

## 이 책의 원칙과 공식 문서의 대응

| 이 책 | 공식 문서의 표현 | 실무 적용 |
| --- | --- | --- |
| 역할·목표·맥락·제약 4요소(12번) | 명확성과 구조화 | 시스템 프롬프트에 역할, 사용자 메시지에 작업 |
| 예시 기반(14번) | few-shot 예시 | 입력/출력 예시 2~3쌍 |
| 결과 형식 지정(13번) | 출력 형식 명시 | 스키마, 표, JSON |
| 단계별 지시(15번) | 프롬프트 체이닝 | 단계마다 별도 호출 |
| 계획시키기(19번) | 사고 유도 | effort 조절 + 계획 요청 |

## XML 태그로 경계 긋기

Anthropic 문서가 반복해서 권하는 방법입니다. 긴 문서와 지시를 섞을 때 특히 효과적입니다.

```xml
<instructions>
아래 <document>를 읽고 핵심 주장 3개를 뽑아라.
각 주장에는 근거 문장을 함께 인용하라.
</instructions>

<document>
...
</document>
```

태그 이름은 자유롭게 정하되, 같은 문서 안에서 일관되게 씁니다.

## 예시를 넣는 법

- 2~3개면 충분합니다. 너무 많으면 토큰만 늘어납니다.
- 예시는 실제로 쓰일 입력과 비슷해야 합니다.
- "이렇게 하지 마세요"보다 "이렇게 하세요" 예시가 효과적입니다.

## 사고를 유도하는 방법의 변화

예전에는 "단계별로 생각해 봐"라는 문장을 넣었습니다. 지금은 모델에 따라 적응형 사고가 기본으로 켜져 있어, 이런 문장의 효과가 줄었습니다. 대신 다음이 더 효과적입니다.

- effort를 올린다 (Claude Code에서 `/effort`)
- 계획을 먼저 요청하고 승인 후 실행한다 (Plan Mode)
- 결과를 검증하는 단계를 프롬프트에 포함한다

## 프롬프트를 평가하는 습관

공식 문서는 성공 기준과 평가를 강조합니다. 실무에서 가장 간단한 형태는 다음과 같습니다.

1. 실제 업무에서 10개 사례를 뽑는다.
2. 각 사례의 정답을 사람이 적어 둔다.
3. 프롬프트를 바꿀 때마다 10개를 다시 돌린다.
4. 통과 개수를 기록한다.

이렇게 하면 "느낌상 좋아졌다"가 아니라 "8/10에서 9/10으로 올랐다"로 이야기할 수 있습니다.

## 정리

- 성공 기준 → 평가 → 초안 → 개선 순서
- 구조는 XML 태그로
- 예시는 2~3개
- 사고는 프롬프트 문장보다 effort·계획·검증으로

---

### 참고한 공식 문서

- Anthropic — Prompt engineering overview: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- Anthropic — Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic Blog — Best practices for prompt engineering: https://claude.com/blog/best-practices-for-prompt-engineering
- Anthropic — Define success criteria and build evaluations: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
