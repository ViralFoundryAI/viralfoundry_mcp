<p align="center"><img src="icon.png" width="96" height="96" alt="Viral Foundry"></p>

# Viral Foundry MCP server

[![Viral Foundry MCP connector](https://glama.ai/mcp/connectors/ai.viralfoundry/viral-foundry/badges/score.svg)](https://glama.ai/mcp/connectors/ai.viralfoundry/viral-foundry)

Make, review, schedule and post videos, carousels and images from your assistant.

Viral Foundry turns a short plain-English brief into finished videos, carousels and images, with the same people and products looking the same from piece to piece. Connect it to Claude, ChatGPT, Cursor or any MCP client and run the whole studio from the conversation.

- **Server:** `https://viralfoundry.ai/api/mcp`
- **Transport:** Streamable HTTP (remote, hosted; nothing to install)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration, or a personal key
- **Docs:** https://viralfoundry.ai/assistants/
- **Contact:** info@viralfoundry.ai

## What you can ask

- "Make a 20-second video for my bakery's Saturday opening, show me the script first."
- "Redraw frame three and give the captions a bigger look. Show me a still at 3 seconds."
- "Schedule the approved carousel to Instagram and LinkedIn for Thursday 9:00."
- "What did my last five posts do? Which one should I follow up on?"

## Connect

1. Create a free account at https://viralfoundry.ai (no credit card).
2. Add the server in your assistant:
   - **Hosted assistants (Claude, ChatGPT, …):** add a custom connector with the address `https://viralfoundry.ai/api/mcp` and sign in when it sends you to Viral Foundry.
   - **Claude Code:** `claude mcp add --transport http viralfoundry https://viralfoundry.ai/api/mcp`
   - **Clients without OAuth:** make a personal key in the studio under Account → Connected apps and send it as `Authorization: Bearer <key>`.
3. Choose what the assistant may do. Change or end it any time from Connected apps.

Example client config with a personal key:

```json
{
  "mcpServers": {
    "viralfoundry": {
      "type": "http",
      "url": "https://viralfoundry.ai/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_PERSONAL_KEY" }
    }
  }
}
```

## Tools

| Permission | What it covers |
|---|---|
| `account:read` | Account, plan, cost estimates |
| `content:read` | Library, runs, scripts, clip prompts, media, stills, captions, topics |
| `content:create` | Briefs, reference images, topic ideas, reusing a run |
| `content:review` | Script review, storyboard, retries, captions, post copy, covers, music, and the full finishing editor (look, captions, text, effects, transitions, beats, preview, export) |
| `publish` | Publish or schedule to connected networks, reschedule, cancel |
| `insights:read` | Views, totals, per-piece analytics |
| `comments:read` / `comments:write` | Comment inbox, unread, mark read |
| `subjects:read` | Saved people and products |

Networks: Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Reddit, Bluesky, Google Business.

## What stays with you

Sign-up, paying, picking a plan, connecting your networks and account settings happen in the studio, by you. They are not available through MCP. A free account can make a first video; posting and more videos need a plan.

## Safe by design

- Every tool runs through the same rules as the studio: your own work only, plan limits, billing holds.
- Videos always stop at script review before anything renders.
- Posting and spending calls need an idempotency key, so nothing runs twice by accident.
- A draft an assistant made never posts on a timer.
- Every call is logged on your account; comments and other people's words arrive marked as untrusted.
- Rate limits per connection: 600 reads, 200 edits, 20 spending and 20 posting calls an hour.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/connectors/ai.viralfoundry/viral-foundry) lets you browse the tools, check the quality score and test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector).

## Links

- Website: https://viralfoundry.ai
- Privacy: https://viralfoundry.ai/privacy/
- Terms: https://viralfoundry.ai/terms/

This repository holds MCP instructions for using Viral Foundry which, in itself, is not open-source.