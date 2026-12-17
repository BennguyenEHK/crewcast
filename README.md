# crewcast

Decide how AI coding work runs (solo or team, which skills, MCP servers and crew) with a local non-generative model and plain rules, before any tokens are spent.

## Architecture

<img src="assets/architecture.svg" alt="crewcast architecture: a prompt goes through yes/no questions answered by a local Ollama model and plain rules into a decision record, which is shadow-logged and evaluated; in team mode a planner allocates work units, a dispatcher starts worker CLIs in git worktrees, and workers report through a mailbox" width="100%"/>

## How it works

1. A Claude Code `UserPromptSubmit` hook (or the `decide` MCP tool, or `crewcast decide "<task>"`) sends each task through a few small questions.
2. A local model (Ollama) answers them; plain rules turn the answers into one **decision record**: `mode` (solo / team), `skills`, MCP servers, `branch`, and the crew.
3. Shadow mode: the record is a suggestion. crewcast logs it next to what actually happened, so agreement can be measured before it is trusted.
4. In **team mode** the approved plan is split into work units, each worker CLI gets its own git worktree, and workers talk through a mailbox (`post_message` / `read_messages` MCP tools).

## Run it

```bash
npm install
npm run build
npm test
```

Install as a Claude Code plugin from `.claude-plugin/plugin.json`, which registers the MCP server and the prompt hook.

## Stack

TypeScript (Node 22) · MCP · Ollama · git worktrees · Claude Code plugin + skill
