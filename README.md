# Gituas MCP server

[![Listed on Find MCP Data](https://findmcpdata.com/servers/gituas/badge.svg)](https://findmcpdata.com/servers/gituas)

Run your social accounts from your AI app. Gituas connects Claude, ChatGPT, VS Code, Cursor and other MCP apps to the Facebook, Instagram, TikTok, YouTube and WhatsApp accounts, and the Telegram bot, that you connected to Gituas.

- **Server address:** `https://gituas.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. No key to copy.
- **Registry name:** `com.gituas/gituas`
- **Website:** https://gituas.com/en/mcp

This repository holds the setup guide. The server itself is a hosted service, so there is nothing to download or run.

## Install

You need a Gituas account with at least one connected social account. Start free at https://gituas.com.

**VS Code**: add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "gituas": { "type": "http", "url": "https://gituas.com/mcp" }
  }
}
```

**Cursor**: add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "gituas": { "url": "https://gituas.com/mcp" }
  }
}
```

**Gemini CLI**:

```
gemini extensions install https://github.com/zorino96/gituas-mcp
```

Then type `/mcp auth gituas` to sign in.

**Claude Code**:

```
claude mcp add --scope user --transport http gituas https://gituas.com/mcp
```

**Claude**: open [Gituas in the Claude Directory](https://claude.ai/directory/connectors/gituas) and press Connect.

The first time an app connects, a Gituas page asks you to choose the workspace and the permissions. Then ask: "List my Gituas accounts."

## What it can do

| Platform | Examples | All tools |
|---|---|---|
| Facebook | Post, schedule, edit; read, answer and hide comments; Messenger replies; Page statistics | [Facebook](https://gituas.com/en/mcp/facebook) |
| Instagram | Photos, Reels, Stories, carousels; comments, mentions and direct messages; statistics | [Instagram](https://gituas.com/en/mcp/instagram) |
| WhatsApp | Messages in the 24-hour window, templates, order notices, number health | [WhatsApp](https://gituas.com/en/mcp/whatsapp) |
| TikTok | Prepares a post that you finish; post status and account rules | [TikTok](https://gituas.com/en/mcp/tiktok) |
| YouTube | Video uploads with a thumbnail; views, likes and comment counts | [YouTube](https://gituas.com/en/mcp/youtube) |
| Telegram | Chats, channel posts, polls, and the bot's profile and commands | [Telegram](https://gituas.com/en/mcp/telegram) |

Some tools to start with: `list_accounts`, `list_comments`, `reply_to_comments`, `list_conversations`, `send_message`, `post_now`, `schedule_post`, `get_insights`.

Try asking:

- "Show me the comments nobody has answered, and draft a reply to each."
- "Schedule this photo on Facebook and Instagram for tomorrow at 8 pm."
- "How did my last five posts do?"

## You stay in control

- There are four permissions: read, post, reply to comments, and send messages. You choose which ones each app gets.
- The server tells the AI app to show you the exact text and wait for your yes before anything public, or anything that reaches a customer.
- You can disconnect an app at any time in Gituas, under Settings, Connected AI apps.

## Price

The free plan allows 30 posts, 100 comment replies and 100 messages a month. Paid plans are on the [pricing page](https://gituas.com/en/pricing).

## Help

hello@gituas.com · [Privacy](https://gituas.com/privacy) · [Terms](https://gituas.com/terms)

Gituas is an independent product. It is not made or endorsed by Meta, TikTok, Google, Telegram, Anthropic, OpenAI or GitHub.

The files in this repository are under the MIT license. The hosted service is under the Gituas terms.
