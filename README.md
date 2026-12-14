# MemoRing for Grok Build (Cursor)

MemoRing is a recording ring: press its button to record a meeting, a conversation or a voice memo, and the MemoMind service transcribes and summarizes it. This plugin connects the agent to your MemoRing recordings so you can ask things like "What did we decide in Tuesday's planning meeting?" or "What follow-ups did I promise this week?".

## What it includes

- **MCP server** `https://mcp.memoring.ai/mcp` (remote, Streamable HTTP). Read-only tools to list and search recordings, read transcripts and summaries, gather decisions and follow-ups, get daily/weekly briefs and search saved memories.
- **Skill** `memoring`: tells the agent when to use these tools and to answer only from what they return, citing the recording.

## Setup

1. Install the plugin.
2. Open **Customize → MCPs**, find `memoring` and click **Sign In**.
3. Sign in with your MemoMind account and approve access. No API key or configuration is needed (OAuth 2.1 with dynamic client registration and PKCE).

You can revoke access at any time in your MemoMind account settings.

## Example prompts

- What are my recent recordings?
- What decisions did we make in my last meeting?
- List my open follow-ups from this week's recordings.

## Privacy and support

- Privacy policy: https://api.memoring.ai/legal/privacy-policy-en
- Terms: https://api.memoring.ai/legal/user-agreement-en
- Support: https://www.memoring.ai/en/support/

Published by DADAO, INC.
