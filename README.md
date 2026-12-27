<p align="center"><img src="images/logo.png" alt="OfficialTest" width="112"></p>

# OfficialTest: Learn & Remember

**Learn anything with your AI and remember it.** The OfficialTest Adaptive Learning Engine learns from your answers and plans every review. Questions you struggle with come back sooner, while those you know well can wait.

OfficialTest connects to the AI app you already use, such as Claude or ChatGPT. Turn your conversations, notes and documents into questions, answer them in your own words, and get feedback on what you missed.

[Website](https://officialtest.org/) · [Set up](https://officialtest.org/setup) · [What your AI can do](https://officialtest.org/what-your-ai-can-do) · [Ready-made decks](https://officialtest.org/#decks) · [Help](https://officialtest.org/support/)

## Connect your AI

OfficialTest is a remote MCP server. There is nothing to install.

```text
https://mcp.officialtest.org/
```

| App | How to add it |
|---|---|
| **Claude** | Add a custom connector and paste the address above |
| **ChatGPT** | Add a custom connector and paste the address above |
| **Claude Code** | `claude mcp add --transport http officialtest https://mcp.officialtest.org/` |
| **VS Code, Cursor and others** | Use the settings below |

```json
{
  "mcpServers": {
    "officialtest": { "url": "https://mcp.officialtest.org/" }
  }
}
```

VS Code uses `servers` instead of `mcpServers`, with `"type": "http"` next to the address.

Press **Connect** and sign in with your email address. You can start for free.

## Try saying

- "Turn these notes into 20 cards."
- "Quiz me on what's due today."
- "Show me the ready-made decks."
- "Which cards do I keep getting wrong?"
- "Import my Anki deck."

## What you can do

- **Create** cards from conversations, documents or any topic.
- **Practise** by voice or typing, one question at a time.
- **Get feedback** that tells you what was right and what was missing.
- **Follow your own plan**, made for you by the Adaptive Learning Engine.
- **See your progress** and the topics that need more work.
- **Import and export** your decks, including from Anki and Quizlet.
- **Explore** ready-made decks, or share your own privately.

## You stay in charge

Your AI works only in your own account and with what others have shared with you. Each action is marked as reading, changing or deleting, so your AI app can ask you first. We never see your chats, only what your AI sends to OfficialTest to do what you asked.

Read the [privacy policy](https://officialtest.org/privacy/) and the [terms](https://officialtest.org/terms/).

## Help

Write to [contact@officialtest.org](mailto:contact@officialtest.org) or visit [help and support](https://officialtest.org/support/).

This page explains how to use OfficialTest. The service's own code is not public.

© 2026 AMH Digital. OfficialTest isn't affiliated with or endorsed by the companies whose apps are named here.
