# ALTR Studio

Make character chats and stories with the AI you already use, add art, and publish them to ALTR Play.

This folder is one plugin for several apps. The work is done by a remote MCP server (`https://api.open.altr.bio/mcp`). The plugin holds its address and two skills. Your AI writes the text and makes the pictures. ALTR keeps your works, the art styles and the place to publish.

## Install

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

Antigravity

```sh
git clone https://github.com/brnd-corp/altr-plugin
agy plugin install ./altr-plugin
```

Gemini CLI

```sh
gemini extensions install https://github.com/brnd-corp/altr-plugin
```

In Claude, ChatGPT and other apps that take a remote MCP server, add `https://api.open.altr.bio/mcp` as a connector. Steps for each app: https://open.altr.bio/en/mcp

## Skills

| Skill | When |
|---|---|
| `create` | Make and edit works, choose an art style, add pictures, publish to ALTR Play, see your numbers |
| `play` | Open a work, chat, read episodes, continue |

Say "Make a character for ALTR", or paste a link and say "Turn this into a story chat". In Claude Code you can also call `/altr:create`.

## What the tools can do in your account

| Tools | What they do |
|---|---|
| `create_work`, `edit_work` | Create a work, and change or delete the text, characters, scenes and settings inside it. They cannot delete a whole work |
| `add_image`, `request_upload` | Add or replace the pictures of a work, and make a private upload link that works for 30 minutes |
| `save_art_style`, `delete_art_style` | Save or delete your own art styles |
| `publish_work` | Prepare a work for publishing and give you a link to confirm. The work goes up only after you choose who can see it and press the button in your browser |
| `export_work` | Make a private download link for a work, open for 30 minutes |
| `save_progress` | Save your place in a story over the last one. While you play, your AI does this every few turns |

The other tools read works, guides, art styles, your numbers and the public links you give, and change nothing. No tool sends messages, makes payments or gives anyone access to your account.

## Good to know

- The first time, your browser opens. Sign in to ALTR, or make an account there, and choose what this app may do.
- Nothing is published from the chat. You open a page in your browser, choose who can see the work (only you, or everyone) and press the button.
- Works published this way are free to open. Prices are set in ALTR Studio.
- Adult works are not available through this connection.

## 한국어

쓰던 AI 와 함께 캐릭터챗과 스토리를 만들고, 그림을 넣고, ALTR Play 에 올립니다. "ALTR 캐릭터 만들어줘" 라고 말하거나, 링크를 붙이고 "이걸로 스토리챗 만들어줘" 라고 하면 됩니다. 올리기 전 마지막 확인은 브라우저에서 직접 누르고, 나만 볼지 모두에게 공개할지도 거기서 고릅니다. 앱별 연결 방법: https://open.altr.bio/mcp

Contact: support@brnd.bio · License: Apache-2.0
