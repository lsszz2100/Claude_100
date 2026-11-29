## 업데이트 3. Claude Code Code Mode — 여러 도구를 한 번에 부리기

> **2026년 11월 Claude Code에 들어온 실험적 기능입니다. 켜는 방법과 언제 쓸지 정리합니다.**

---

## 무엇인가

Code Mode는 Claude가 도구를 하나씩 호출하는 대신, **여러 도구 호출을 담은 JavaScript 한 조각을 작성해 한 번에 실행**하는 방식입니다.

| 구분 | 일반 모드 | Code Mode |
| --- | --- | --- |
| 호출 방식 | Bash, Read, Edit를 하나씩 요청 | JavaScript로 묶어서 실행 |
| 결과 처리 | 매 결과를 읽고 다음 결정 | 병렬 실행, 결과를 다음 호출에 전달, 필요한 출력만 반환 |
| 왕복 | 도구 수만큼 | 1회로 압축 가능 |
| 상태 | — | 실험적(opt-in) |

Anthropic은 이 기능을 Claude Code v2.1.323에서 실험적으로 내놓았습니다.

## 지원 범위

- 모델: Claude Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2
- 환경: 네이티브 빌드의 대화형 터미널, v2.1.323 이상
- Windows는 Git for Windows 필요
- 인증: Anthropic API 또는 Claude 구독
- 제한: Bedrock·Google Cloud 경유는 지원되지 않음

## 언제 유용한가

- 여러 파일을 동시에 읽어 비교할 때
- 명령 결과를 다음 명령의 인자로 넘기는 파이프라인
- 로그를 훑고 오류만 추려낼 때
- 같은 패턴의 수정을 여러 파일에 적용할 때
- 테스트 목록을 뽑아 순서대로 실행할 때

## 언제 쓰지 말아야 하나

- 파일 하나를 읽고 고치는 단순 작업 — 일반 모드가 더 투명합니다
- 승인 지점을 하나하나 확인해야 하는 민감한 변경
- 회사 정책상 코드 실행이 제한된 환경

## 실무에서의 주의

공식 문서에는 이 모드의 성능 수치나 토큰 절감 수치가 공개되어 있지 않습니다. 그러니 "무조건 빨라진다"가 아니라 "왕복이 줄어드는 작업에서 유리하다" 정도로 이해하는 편이 정확합니다. 또한 Claude가 기다리는 코드는 10분에서 멈춘다는 제약이 있습니다. 오래 걸리는 빌드나 배치는 Code Mode에 넣지 마세요.

## 팀에 도입할 때

1. 한 명이 먼저 켜서 일주일 써 봅니다.
2. 어떤 작업에서 왕복이 줄었는지 기록합니다.
3. 그 작업 유형만 팀 가이드에 넣습니다.
4. 민감한 저장소에는 끄는 규칙을 둡니다.

## 정리

- Code Mode는 "도구 호출을 코드로 묶는" 실험 기능
- 여러 파일·여러 단계 작업에서 왕복이 줄어듦
- 단순 작업·민감 작업에는 일반 모드가 낫다
- 버전 요구사항과 인증 경로를 먼저 확인

---

### 참고한 공식 문서

- Claude Code Docs — Changelog (v2.1.323, 2026-11): https://code.claude.com/docs/en/changelog
- Claude Code Docs — Model configuration: https://code.claude.com/docs/en/model-config
- MarkTechPost — Anthropic Adds Code Mode to Claude Code (2026-11-17): https://www.marktechpost.com/2026/11/17/anthropic-claude-code-code-mode-javascript-tool-calls/
