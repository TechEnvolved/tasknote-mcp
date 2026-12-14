# TaskNote MCP Server (Windows)

Built-in local **Model Context Protocol (MCP)** stdio server shipped directly inside [TaskNote for Windows](https://www.task-note.com/product/windows) (`v1.0.45`). Let **Claude Code**, **Claude Desktop**, **OpenAI Codex CLI**, **Cursor**, or **Windsurf** search, create, and append notes straight into your local SQLite database with zero cloud sync or external scripts.

- Official MCP guide: https://www.task-note.com/features/mcp
- TaskNote for Windows: https://www.task-note.com/product/windows
- Download Windows installer: https://www.task-note.com/download

---

## Why local MCP inside TaskNote

- **100% local stdio transport:** Runs directly between your AI client and `tasknote-desktop.exe --mcp` on Windows 10/11. No cloud tokens or Node wrapper scripts required.
- **SQLite-backed privacy:** Notes live in your local TaskNote database on your PC and stay readable offline with zero cloud lock-in.
- **Notes + Kanban context:** Keep specs, bug logs, checklists, and board tasks together in one fast desktop app.
- **Clean Markdown export:** Export any AI-written note as plain `.md` files anytime.
- **Pricing:** Free plan included (`50` notes, `10` folders, `50` tasks, `3` boards), or a one-time `$29` Lifetime unlock.

---

## Quick Setup (3 Steps)

1. Install and open **TaskNote for Windows** (`v1.0.45+`).
2. Press **`Ctrl+K`** and select **AI assistant (MCP)** to copy the ready-made stdio config snippet (using your exact local `tasknote-desktop.exe` path).
3. Paste the `tasknote` server block into your MCP client config:

```json
{
  "mcpServers": {
    "tasknote": {
      "command": "tasknote-desktop.exe",
      "args": ["--mcp"]
    }
  }
}
```

> Replace `"tasknote-desktop.exe"` with the exact path copied from `Ctrl+K -> AI assistant (MCP)` if it is not on your `PATH`.

See ready-to-use client snippets in [`examples/`](./examples/):
- [`examples/claude-code.mcp.json`](./examples/claude-code.mcp.json)
- [`examples/claude-desktop.json`](./examples/claude-desktop.json)

---

## What Your AI Coding Agent Can Do

- **Create and organize notes:** Save architecture summaries, API notes, or research straight into named folders on your PC.
- **Append and update existing notes:** Add debugging findings, benchmarks, or release checklists to existing notes by title or ID.
- **Full-text search:** Recall past decisions, prompts, and runbooks in milliseconds.
- **Workflow context alongside Kanban:** Keep implementation plans right next to your boards and system-tray reminders.

Example prompt for Claude Code or Codex:
```text
Save this debugging plan and root cause summary to my "Windows Bugs" folder in TaskNote.
```

---

## Related Guides & Resources

- [MCP Server Features & FAQ](https://www.task-note.com/features/mcp)
- [Guide: Save Notes From AI Chats to TaskNote](https://www.task-note.com/blog/save-ai-chat-notes-to-tasknote)
- [Guide: Turn Voice Dictation Into Markdown Notes](https://www.task-note.com/blog/voice-to-markdown-notes-windows)
- [llms.txt for AI Assistants](https://www.task-note.com/llms.txt)
