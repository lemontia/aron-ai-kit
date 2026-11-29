# 옵시디언 커넥터 붙이기 전 확인표 + 시험 볼트

아론AI 69편에서 쓴 것입니다. 옵시디언 공식 도움말(Connectors · Obsidian CLI · Headless)과 obsidianmd/obsidian-skills 저장소를 바탕으로 했습니다(2026-11-29 기준).

## 붙이는 법

| 어디에 | 어떻게 |
|---|---|
| Claude · ChatGPT(Codex) | 플러그인 목록에서 Obsidian 고르기 |
| Claude Code | `claude plugin marketplace add obsidianmd/obsidian-skills` → `claude plugin install obsidian@obsidian-skills` · 업데이트는 `claude plugin update obsidian@obsidian-skills` |
| Cursor · Hermes · Kiro | 각자 장터 |
| 그 밖의 AI 도구 | `npx skills add https://github.com/obsidianmd/obsidian-skills` |

## 붙이기 전에 볼 것

| | 확인할 것 | 왜 |
|---|---|---|
| 1 | 내 노트가 어디로 가나 | 커넥터 자체는 아무것도 보내지 않지만, AI 가 읽은 노트는 대화의 일부가 되어 그 AI 회사의 모델이 처리한다. 회사 일·개인 기록은 다른 볼트로 나눠 두기 |
| 2 | 명령줄 도구(Obsidian CLI)를 켤지 | 켜면 AI 가 켜 둔 앱에서 노트를 찾고 고칠 수 있다. 1.12 이상 설치판 · 설정에서 직접 켬 |
| 3 | 클라우드에서 도는 AI 인가 | 명령줄 도구가 안 되고, 헤드리스를 쓰면 로그인과 볼트 동기화가 그 클라우드 안에서 일어난다 |
| 4 | 옵시디언 판 | 옛 판이면 먼저 올려 두기 |

## 시험 볼트

`시험볼트/회의/` 에 지어낸 회의 메모 셋이 있습니다. 진짜 볼트 대신 이 폴더를 옵시디언에서 볼트로 열고, AI 에게 '회의 메모에서 할 일을 뽑아 할 일마다 노트(담당자·마감일·상태 속성)를 만들고, 할 일 표(베이스)와 프로젝트 관계 캔버스를 만들어 줘'처럼 시켜 보세요. 영상에서는 커넥터 없이/있이 두 벌로 같은 지시를 해서 비교했습니다.

메모에 없는 값(완료 여부 · '다음 주 수요일' 같은 날짜)을 AI 가 채워 넣을 수 있으니 결과 표는 한 번 확인하세요.

## 출처

- https://obsidian.md/help/connectors
- https://obsidian.md/help/cli
- https://obsidian.md/help/headless
- https://github.com/obsidianmd/obsidian-skills
