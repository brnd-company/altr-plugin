# ALTR Studio 플러그인

Claude 와 Codex 안에서 ALTR 작품을 만들고, 그림을 넣고, ALTR Play 에 올리고, 숫자를 보고, 작품을 즐깁니다.
폴더 하나가 Claude 플러그인이면서 Codex 플러그인입니다. 기능은 원격 MCP 서버(`https://api.open.altr.bio/mcp`)에 있고, 플러그인은 그 주소와 쓰는 법(스킬 두 개)만 담습니다.

글과 그림은 사용자의 AI 가 만듭니다. ALTR 은 작품 저장, 그림체와 프롬프트, 올릴 자리를 줍니다.

## 설치

Claude Code

```sh
claude plugin marketplace add https://open.altr.bio/connect/marketplace.json
claude plugin install altr@altr
claude mcp login altr
```

Codex

```sh
codex plugin marketplace add brnd-corp/altr-plugin
codex plugin add altr@altr
codex mcp login altr
```

claude.ai 와 ChatGPT 는 플러그인 없이 커넥터로 주소를 넣습니다. 앱별 방법은 https://open.altr.bio/connect/guide.md 에 있습니다.

## 스킬

| 스킬 | 언제 |
|---|---|
| `create` | 작품 만들기·고치기, 그림체와 그림, ALTR Play 에 올리기, 내 작품 숫자 |
| `play` | 작품 열기, 대화, 회차 읽기, 이어 하기 |

부르는 이름은 `/altr:create`, `/altr:play` 입니다. "ALTR 캐릭터 만들어줘" 나 "(유튜브 링크) 이걸로 스토리챗과 캐릭터 만들어줘" 처럼 말해도 열립니다.

## 알아 둘 것

- 처음 쓸 때 브라우저에서 ALTR 에 로그인하고 켤 권한을 고릅니다. ALTR 계정이면 누구나 쓸 수 있습니다.
- ALTR Play 에 올리는 마지막 확인은 브라우저에서 직접 누릅니다. 올라간 작품은 무료이고 본인만 봅니다. 공개와 판매는 ALTR Studio 에서 합니다.
- 19세 작품은 이 연결에서 열리지 않습니다.

문의: support@brnd.bio · 라이선스: Apache-2.0
