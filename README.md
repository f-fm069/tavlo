# Tavlo

**AI conversations as blocks on a board, instead of one endless chat.**

Linear chats get messy fast: side topics bury the main thread, and picking up an old topic means searching. Tavlo puts each conversation on a board as a block. You branch off side topics into their own blocks, connect blocks with lines, and Claude uses what is connected.

**Try it:** https://f-fm069.github.io/tavlo (three example boards are included, no key needed to look around)

![A board with connected conversation blocks](screenshots/board-construction.png)

## What it does

- **Boards** – one board per topic, as tabs.
- **Conversation blocks** – each block is its own chat with Claude. Open several side by side, right on the board.
- **Branching** – click a dot on a block to start a deep dive in that direction, or select text in an answer and branch from it. Claude also suggests a branch when a side topic deserves its own block.
- **Connections that matter** – drag a dot onto another block to connect them. Connected blocks are fed into the conversation in full; the rest of the board is known as short background summaries. Connections get labels (Deep dive, Alternative, Requirement …), chosen by you or by Claude.
- **Notes** – facts, requirements and constraints as blocks that conversations can draw on.
- **Summary and to-do blocks** – update themselves from the conversations on the board.
- **Arrange and overview** – tidy the board into a tree from left to right, or zoom out to see everything.
- **English and German** interface.

![An open conversation with its connected blocks](screenshots/conversation.png)

## How to use it

1. Open https://f-fm069.github.io/tavlo
2. Click ⚙ (Settings) and paste your own [Anthropic API key](https://console.anthropic.com/).
3. Create a board, double-click the board to add a block, and start talking.

You pay Anthropic directly for what you use. The default models are `claude-sonnet-5-5` and `claude-haiku-5-5` for quick tasks; you can change both in Settings.

## Privacy

Tavlo is a single static HTML file. There is no server and no account.

- Your boards are stored in your browser (IndexedDB). Clearing site data deletes them, so use **Settings → Export** for backups.
- Your API key is stored only in your browser and is sent only to `api.anthropic.com`.
- Messages go directly from your browser to Anthropic's API.

Treat the key like a password: don't use Tavlo on a shared computer with your key saved.

## Run it yourself

Download `index.html` and open it from any static web server (for example `python3 -m http.server`). No build step, no dependencies.

## Related tools

Tavlo is not the only canvas for AI conversations. If you want a polished, hosted product, look at [Slashspace](https://slashspace.ai/) or [Flowith](https://flowith.io/). Tavlo started as a personal tool built in a day with Claude, and is free and open source.

## License

MIT © 2026 Fehim Mujkic
