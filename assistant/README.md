# Biddle for assistants

Biddle reads a product team's Slack, GitHub and connected tools and keeps the team's record: what was decided, what is open and who waits on whom. This plugin lets your assistant read that record as you, so it can tell you what is waiting on you and since when, what changed since yesterday, where a piece of work stands and who to ask.

It is made of instructions and a connector only: no hooks, no scripts, no local server. Nothing runs on your computer.

## What it contains

- Four skills, plain instruction files you can read in `skills/`:
  - `biddle-waiting-on-me`: what waits on you, what you promised and what you wait on others for, with the days each has waited. Written for an assistant that checks on a schedule and writes to you first: it says something only when something is new.
  - `biddle-what-changed`: what moved, what was decided, what shipped and what is blocked over a period.
  - `biddle-work-status`: where a product, project, feature, decision or pull request stands, with links to the sources.
  - `biddle-who-to-ask`: who owns, decided or last worked on something, with the reason.
- Biddle's MCP server, `https://api.askbiddle.ai/mcp`, as a remote connector. You sign in to Biddle with Slack and approve the connection on Biddle's consent page.

## What you need

A Biddle workspace: Biddle installed in your team's Slack, a Biddle seat, and agent access on for your workspace (Biddle Settings > Agent access). Your assistant sees exactly what you see in Biddle, never more.

## Install

If you already use the `biddle` plugin in Claude Code, you do not need this one there: both connect the same Biddle server.

In a Claude app that takes a plugin upload: zip the contents of this folder so that `.claude-plugin/plugin.json` sits at the top of the zip, upload it where the app adds plugins, then connect Biddle when the app asks.

You can also connect Biddle without the plugin, as a custom connector: see https://askbiddle.ai/docs/agents.

## Example prompts

- "What is waiting on me in Biddle, and since when?"
- "What changed on our products since yesterday?"
- "Where does the onboarding redesign stand, and who should I ask about it?"

## What is sent, and what Biddle keeps

The plugin has no code, so nothing is sent unless your assistant calls one of Biddle's tools. A call sends that tool's arguments (for example a teammate's name, a product, dates or search words) to `https://api.askbiddle.ai/mcp` under your sign-in. The skills in this plugin call read tools only, and they do not tell your assistant to send your conversation, your files or anything from your other apps to Biddle.

Biddle's call log keeps one row per call for 90 days: which tool, when, whether it worked, the size of the answer and how long it took. The log holds neither the arguments nor the answer. Biddle also keeps a record of the connection itself: the access token as a hash, the grant, the connected tool's name, and the IP address and browser used. The privacy policy lists these and how long each is kept.

The connector also lists Biddle's other tools when they are on for you (dashboards, apps, your action-item list). What each one does and the permission it needs are described at https://askbiddle.ai/docs/agents.

## Sign-in and revoking

A sign-in lasts up to 90 days, or 30 days without use; after that your assistant asks you to sign in again. Biddle Settings > Agent access lists your connections; Revoke stops one at once.

## Support

contact@askbiddle.ai

[Privacy](https://askbiddle.ai/privacy) | [Terms](https://askbiddle.ai/terms) | [Docs](https://askbiddle.ai/docs/agents)
