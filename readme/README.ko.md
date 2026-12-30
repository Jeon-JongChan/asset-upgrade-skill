# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · **한국어** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md)

Asset Up은 게임을 만드는 코딩 에이전트용 Markdown 스킬입니다. “숲이 평면적이야”, “타격감이 약해”처럼 느낀 점을 평소 쓰는 언어로 설명하세요. 에이전트가 실제 장면에서 사용 중인 에셋을 찾아 개선 계획을 세우고 적용 결과를 확인합니다.

[공정 23개](../skills/asset-up/references/pipelines.md) · [용어 470개](../skills/asset-up/references/terms.md) · [증상별 찾기](../skills/asset-up/references/symptoms.md) · [실행 규칙](../skills/asset-up/references/run.md)

## 이렇게 요청해 보세요

> asset-up으로 2D 플랫폼 게임의 납작해 보이는 숲을 개선해 줘. 충돌 판정과 픽셀 팔레트는 유지하고, 수정 전에 아트 방향을 내가 고르게 해 줘.

[2D 배경 공정](../skills/asset-up/references/pipelines/tile.md)에서는 명암과 거리감(`tile-4`), 시차 스크롤(`tile-5`), 전경 가림(`tile-6`)을 살펴봅니다. 방향을 고른 뒤에는 카메라가 움직여도 적과 착지 지점이 보이는지 확인할 수 있습니다.

## 프로젝트에 설치하기

[`skills/asset-up/`](../skills/asset-up/) 폴더 전체를 에이전트의 스킬 디렉터리에 복사하세요. 아래 표의 경로를 열었을 때 `SKILL.md`와 `references/`가 바로 보이면 됩니다. 스킬을 불러오는 데 스크립트 실행이나 패키지 설치가 필요 없습니다.

| 에이전트 | 프로젝트 폴더 | 호출 방법 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | `/` 입력 후 `asset-up` 선택 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | `asset-up`을 사용해 달라고 요청 |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex, Cursor 에이전트 창, Gemini CLI, Antigravity는 한 번 설치한 폴더를 공유합니다. Claude Code는 별도 경로를 사용합니다. 파일을 읽을 수 있는 다른 에이전트에는 [SKILL.md](../skills/asset-up/SKILL.md) 경로와 작업 내용을 함께 알려 주세요.

### 설치 확인

> asset-up에서 `prop-4`를 찾아 적용 기법과 합격 기준을 알려 줘. 파일은 수정하지 마.

**Bevel**과 **Weighted Normals**, 물체를 회전해도 반사광이 안정적인지 확인한다는 내용이 나오면 됩니다. [해당 단계](../skills/asset-up/references/pipelines/prop.md)를 찾지 못하면 폴더가 `asset-up/asset-up/`처럼 중복됐는지 확인하세요.

## 작업 방식 선택하기

- **전체 개선** — “asset-up으로 검을 개선해 줘. 플레이어가 손에 든 상태에서 윤곽, 모서리 가공, 재질까지 확인해 줘.”
- **계획만** — “야간 시장의 조명 개선 계획을 세워 줘. 파일은 건드리지 말고 변경 항목과 검사 방법을 알려 줘.”
- **직접 선택** — “마법 이펙트 두 가지 안을 화면 차이와 성능 비용으로 비교해 줘. 내가 선택하면 진행해 줘.”

## 작업 결과 확인

에이전트는 관련 자료만 읽고 단계 ID를 기록하며 필요한 단계를 추가합니다. 결과 보고서에는 변경 후 검증한 내용, 유지하거나 제외한 항목, 아직 확인하지 못한 부분이 구분됩니다. 장면 실행이나 프레임 시간 측정에는 게임 개발 도구에 대한 접근 권한이 필요합니다.

용어별 한국어 뜻과 활용 예시는 [게임 제작 용어 사전](../game-art-glossary.md)에서 확인할 수 있습니다.
