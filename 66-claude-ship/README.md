# 클로드 /ship · Claude Ship 켜기 전 확인표

아론AI 66편에서 정리한 확인표입니다. 공식 발표(2026-11-23)와 공식 문서, 해외 사용자 보고를 바탕으로 했고,
**저희가 직접 켜 본 것은 아닙니다**(2026-11-28 기준 · 팀 에이전트 셋은 베타라 바뀔 수 있습니다).

## /ship 치기 전에 (개인)

| | 확인할 것 | 왜 |
|---|---|---|
| 1 | 올라가면 안 되는 파일이 없나 | /ship 은 커밋하지 않은 변경을 새 파일까지 전부 커밋할 수 있고, 확인 창을 띄우지 않습니다 |
| 2 | 파일 안에 열쇠 값(API 키·비밀번호)이 없나 | 비밀 정보는 파일 이름(.env 등)으로만 거릅니다. 메모 파일 안의 값은 그대로 올라갈 수 있습니다 |
| 3 | 공개 저장소인가 | 커밋 메시지는 세션 대화를 보고 Claude 가 씁니다. PR 을 볼 수 있는 사람은 누구나 읽습니다 |
| 4 | 권한 모드 | 자리를 비울 거면 auto 모드. 직접 허락하는 모드는 묻는 자리마다 기다리고, bypassPermissions 모드에선 지켜보기가 아예 시작되지 않습니다 |
| 5 | 지켜보는 동안의 내 컴퓨터 | 지켜보기는 내 컴퓨터에서 내 GitHub 로그인으로 돕니다. 기본 브랜치에 합치거나 내 브랜치에 올릴 수 있는 사람을 모두 믿을 수 있는 저장소에서만 쓰고, 다음 작업은 다른 폴더에서 하세요 |
| 6 | 기본 브랜치에서 치나 | 기본 브랜치면 새 브랜치를 만들어 푸시·PR 까지 갑니다 |

## 팀 에이전트(Code Review · PR Steward · Claude Approvals)를 켜기 전에 (Team · Enterprise)

| | 확인할 것 | 왜 |
|---|---|---|
| 1 | 돈 | 쓴 토큰만큼 요금제와 따로 청구됩니다. 리뷰 한 건 정해진 값이 없습니다 |
| 2 | PR Steward 상한 | 상한을 직접 정하기 전까지는 상한이 없습니다 |
| 3 | 관찰 모드도 청구 | 정책이 Claude 리뷰를 쓰면 관찰 모드에서도 리뷰 비용이 나갑니다 |
| 4 | 끄는 순서 | 조직 설정에서 추가 사용량을 꺼도 켜 둔 에이전트는 계속 돌고 청구됩니다. 에이전트를 먼저 끄세요 |
| 5 | 사람 없이 합쳐지나 | 자동 합치기·합치기 대기열 + 사람 승인을 요구하지 않는 정책이면 아무도 손대지 않은 변경이 합쳐질 수 있습니다. 승인할 사람 수 0명, 또는 1명인데 작성자 본인이 채울 수 있으면 작성자 말고는 아무도 안 봅니다 |
| 6 | 정책 조건이 PR 글에 흔들리나 | Claude 가 판단하는 조건은 PR 에 적힌 글로 흔들 수 있습니다. 중요한 경로는 Claude 판단을 읽지 않고 사람을 요구하는 규칙으로 |

## 켜는 순서

1. Code Review 만 저장소 하나에 켜고 리뷰가 쓸 만한지 본다(공식 안내도 '저장소 하나에, 에이전트 하나씩')
2. 승인 정책은 관찰 모드로 두고, Claude 가 승인했을 PR 과 사람이 승인한 PR 이 얼마나 같은지 본다
3. 실제로 막는 걸 켤 때는 모든 경로에 '작성자가 아닌 사람 한 명' 규칙부터 둔다(아래 공식 예시)
4. 문서 수정처럼 위험이 적은 경로만 하나씩 Claude 승인으로 넘긴다

공식 문서의 예시 규칙(그대로 옮김):

```yaml
# .claude/approvals.yml
version: 1
rules:
  - purpose: "A change takes one person who isn't an author."
    paths: ["**"]
    nested: inherit
    verdict:
      claude: comments
      seats: [{ count: 1, from: [humans, "!pr/authors"] }]
    advisory: [claude/code_review]
```

- `"!pr/authors"` 가 작성자를 뺍니다. 스크립트·에이전트가 쓰는 계정은 `humans` 자리를 채울 수 있으니, 막으려면 그 로그인을 `"!계정이름"` 으로 더합니다

## 출처

- 발표: https://claude.com/resources/articles/introducing-claude-ship
- /ship 문서: https://code.claude.com/docs/en/ship-command
- Claude Ship 문서: https://code.claude.com/docs/en/claude-ship
- 승인 정책과 GitHub 규칙: https://code.claude.com/docs/en/approvals-github-rules
- 알려진 버그(2026-11-28 열림): 한글 브랜치 이름이면 리뷰만 하고 멈춤 https://github.com/anthropics/claude-code/issues/112183
