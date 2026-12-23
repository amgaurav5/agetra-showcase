# Agetra: the home for AI agents

Agetra shows what your AI agents actually did: every run, step, error, cost and result in one place, whichever framework the agent was built with.

**[Live product (public beta)](https://agetra.embarko.app)** · **[1-minute demo video](https://agetra.embarko.app/demo/agetra-demo.mp4)** · **[Docs](https://agetra.embarko.app/docs)**

> This page is a product overview. The source code is private; I'm happy to walk through it on a call.

## The problem

Teams build agents in different places: Python scripts, the OpenAI Agents SDK, LangGraph, Claude Code tasks, n8n. When an agent fails or quietly stops doing its job, nobody has one place to see what happened, where it broke or whether it is achieving its purpose.

## What it does

- **Connect:** bring an agent from a Python SDK, OpenAI Agents, LangGraph, OpenTelemetry or a plain HTTP report. A coding agent can do the setup with a one-time code.
- **Observe:** runs, nested traces, tool errors, estimated cost and results for each agent.
- **Build:** create agents inside Agetra, with time and step limits.
- **Manage:** workspaces, five roles, key rotation and an audit log.

## Decisions worth talking about

| Decision | Why |
|---|---|
| Prompts and tool arguments are not stored by default | You can see what happened without collecting private data |
| "Connected" appears only after the first real run arrives | A setup screen that says success too early hides broken setups |
| Setup uses a one-time code, not a pasted key | The key never has to appear in a chat or a prompt |
| Every retried event has a unique ID | Retries don't create duplicate runs |
| SQLite first, PostgreSQL later | Simple to run for a beta; the migration cost is already mapped |

## How it is built

Next.js, TypeScript, Tailwind CSS, SQLite with Drizzle, and a Python SDK. App integrations run through viaSocket. Changes go through pull requests, automated checks, a staging environment and a smoke test after release.

I built this as a personal project, using Claude Code as my coding assistant.

## Known limits

It is a beta. Rate limits are kept in memory, there has been no load test yet, and Node.js uses a helper file instead of a package.

## About me

Gaurav Singh, Technical Project Manager working on API integrations and AI agents. [LinkedIn](https://www.linkedin.com/in/gaurav-singh-ise)
