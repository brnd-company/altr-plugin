# ALTR Studio for Claude

Make character chats and stories with Claude, add art, and publish them to ALTR Play.

The plugin holds two skills and the address of one remote MCP server, `https://api.open.altr.bio/mcp`. It has no scripts of its own.

## Skills

| Skill | When |
|---|---|
| `create` | Make and edit works, choose an art style, add pictures, publish to ALTR Play, see your numbers |
| `play` | Open a work, chat, read episodes, continue |

Say "Make a character for ALTR", or paste a link and say "Turn this into a story chat".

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

## Sign in

The first time, your browser opens. Sign in to ALTR with a code sent to your email, or make a free account there, and choose what Claude may do. You can end the connection at any time in the settings of Claude.

## What is sent to ALTR

- What a tool is called with: the text, settings and pictures of the works you make, searches, and the reference links you give. Words you wrote in the conversation are included when they go into a work.
- While you play a story, Claude saves your place every few turns: the episode, the scene, a short summary of the story so far and how the characters feel about you.
- ALTR does not receive the rest of the conversation.
- ALTR reads a public page or video when you give its link as a reference, to make notes from it.
- ALTR does not generate pictures. It writes image prompts and keeps the pictures you bring.

Privacy policy: https://open.altr.bio/en/privacy

## What can run on your computer

- To add a picture file from your computer, Claude may run one command that uploads the file you chose to ALTR. You can also choose the file yourself in your browser.
- If you already have the `altr` command, Claude may use it to edit a work as files in a folder.

## Good to know

- Nothing is published from the chat. You open a page in your browser, choose who can see the work (only you, or everyone) and press the button.
- Works published this way are free to open. There are no payments in this connection.
- Adult works are not available through this connection.

Steps for each app: https://open.altr.bio/en/mcp
Support: https://open.altr.bio/en/support · support@brnd.bio
License: Apache-2.0
