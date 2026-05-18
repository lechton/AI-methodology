# Ten Power-User Lectures — The Essential Claude Code Curriculum

A distilled syllabus for a developer who already knows Python, Vue, Nuxt, Svelte, and SvelteKit and wants to operate Claude Code at a senior level. Ten lectures, each one anchored to the documentation files that matter, each one deep enough to stand on its own.

---

## Lecture 1 — The Agentic Loop And The Mental Model Of Claude Code

Reason, choose a tool, run it, observe, repeat. Why every advanced technique downstream is just a way to shape one of those four steps. Establishes the vocabulary — tool, agent, session, context, hook, skill, subagent, plugin — that the rest of the series depends on.

**Sources:** `how-claude-code-works.md`, `agent-sdk__agent-loop.md`, `glossary.md`.

---

## Lecture 2 — Context Engineering: CLAUDE.md, The Context Window, And The Claude Directory

The three layers of state a power user must control. Project-level memory through CLAUDE.md at root, sub-package, and global levels. The live token budget and how compaction decides what to keep. The on-disk Claude folder where sessions, settings, hooks, skills, and plugins actually live.

**Sources:** `memory.md`, `context-window.md`, `claude-directory.md`.

---

## Lecture 3 — Permissions, Sandboxing, And The Safety Boundary

The full permission model — ask, allow, deny, the permission modes, sandbox profiles. How to grant Claude the maximum useful authority on your machine without surrendering control, and where the line sits between "operate autonomously" and "ask before every shell command."

**Sources:** `permissions.md`, `permission-modes.md`, `sandboxing.md`.

---

## Lecture 4 — The Built-In Tools And The CLI Surface

Every native tool Claude can call — Read, Write, Edit, Bash, Glob, Grep, WebFetch and the rest — and every CLI flag worth knowing, treated as a single coherent API for scripting Claude into a Python project or a SvelteKit pipeline. Includes headless invocation from a shell script or `package.json`.

**Sources:** `tools-reference.md`, `cli-reference.md`, `commands.md`, `headless.md`.

---

## Lecture 5 — MCP, The External Nervous System

Why MCP is the single highest-leverage extension point. The conceptual model of an MCP server, the wire protocol at a useful depth, and worked examples of wiring Claude Code to a Postgres database, a browser controller, a Slack workspace, and an internal HTTP API the way a senior engineer would.

**Sources:** `mcp.md`.

---

## Lecture 6 — Skills: Reference, Action, And Namespaced

The most flexible primitive in the entire system. How to design a skill that Claude auto-invokes correctly, how to ship a user-invocable slash command, how to compose skills into a multi-step playbook, and how skill namespacing works once you start shipping them as plugins.

**Source:** `skills.md`.

---

## Lecture 7 — Subagents And Agent Teams: Context Isolation And Parallelism

When to spawn an isolated worker, when to coordinate a full team across channels, and how to brief them so the summaries that come back are actually useful. The economics of subagents in tokens, and the patterns that work for parallel research, parallel review, and parallel debugging.

**Sources:** `sub-agents.md`, `agent-teams.md`, `channels.md`.

---

## Lecture 8 — Hooks: Deterministic Automation Around A Non-Deterministic Agent

The hook event surface, the four payload types — script, HTTP request, prompt, subagent — and how to encode invariants that no amount of prompting can replace. Worked examples: lint after every edit, block secrets before commit, post a Slack message when a long task finishes.

**Sources:** `hooks-guide.md`, `hooks.md`.

---

## Lecture 9 — Plugins And Marketplaces: Packaging Expertise Into Reusable Units

How to bundle skills, hooks, subagents, and MCP servers into a single installable, namespaced plugin. Manifest format, dependency declarations, version pinning, and the publishing and discovery story for marketplaces — both internal and public.

**Sources:** `plugins.md`, `plugins-reference.md`, `plugin-marketplaces.md`.

---

## Lecture 10 — The Claude Agent SDK: Building Your Own Agent On The Same Engine

Crossing the line from user to builder. The Python and TypeScript entry points, custom tools, system prompt control, structured outputs, session management, observability, and secure deployment — the minimum a power user needs in order to ship a production agent that reuses Claude Code's engine.

**Sources:** `agent-sdk__overview.md`, `agent-sdk__python.md`, `agent-sdk__custom-tools.md`, `agent-sdk__modifying-system-prompts.md`, `agent-sdk__structured-outputs.md`, `agent-sdk__sessions.md`, `agent-sdk__observability.md`, `agent-sdk__secure-deployment.md`.

---

**The arc.** Lectures 1 to 3 build the mental model, the state layer, and the safety boundary. Lecture 4 is the operating surface. Lectures 5 to 9 are the five extension primitives, taught in the order that maximizes leverage. Lecture 10 turns everything you've learned into a foundation for building agents of your own.
