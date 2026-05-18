# Lecture Series — Becoming an Advanced Claude Code User

A pedagogically sequenced syllabus that takes a developer with Python, Vue, Nuxt, Svelte, and SvelteKit experience from first launch through full mastery of Claude Code and the Claude Agent SDK. Thirteen modules, ninety lectures, each anchored to one or more files in the official documentation set.

---

## MODULE 1 — Foundations: What Claude Code Is And How It Thinks

**Lecture 1.1 — The Anatomy of an Agentic Coding Tool**
A grounded definition of Claude Code: what makes it agentic rather than autocompletive, and why that matters for non-trivial work in a Python or Nuxt codebase. Sources: `overview.md`, `how-claude-code-works.md`.

**Lecture 1.2 — The Surfaces: Terminal, VS Code, JetBrains, Desktop, Web, Chrome**
A tour of every place Claude Code can run and which surface fits which workflow — local Python scripting versus reviewing a SvelteKit pull request from the train. Sources: `overview.md`, `platforms.md`, `desktop.md`, `claude-code-on-the-web.md`, `chrome.md`, `vs-code.md`, `jetbrains.md`.

**Lecture 1.3 — The Glossary You Wish You Had On Day One**
Tools, agents, hooks, skills, subagents, plugins, contexts, sessions, channels — the vocabulary the rest of the series depends on. Source: `glossary.md`.

**Lecture 1.4 — The Agentic Loop In Detail**
Reasoning, tool selection, tool execution, observation — how Claude decides what to run next, and what that implies for how you should phrase tasks. Sources: `how-claude-code-works.md`, `agent-sdk__agent-loop.md`.

---

## MODULE 2 — Installation, Setup, And First Sessions

**Lecture 2.1 — Installing Claude Code Across Operating Systems**
Native installer, Homebrew, WinGet, apt, dnf, apk — and when to choose each. Sources: `setup.md`, `overview.md`.

**Lecture 2.2 — Authenticating Your First Session**
Claude subscription, Anthropic Console, third-party providers, and the trade-offs between them. Sources: `authentication.md`, `third-party-integrations.md`.

**Lecture 2.3 — The Quickstart Walkthrough**
From `claude` in your terminal to your first edited file in a Python project. Sources: `quickstart.md`, `desktop-quickstart.md`, `web-quickstart.md`.

**Lecture 2.4 — Working Inside A Dev Container**
Isolating Claude Code's blast radius in a container — how this maps to a typical Python or Node project layout. Source: `devcontainer.md`.

**Lecture 2.5 — When Installation Fails**
Reading installer logs, fixing permission and PATH issues, and reinstalling cleanly. Sources: `troubleshoot-install.md`, `troubleshooting.md`.

---

## MODULE 3 — Interactive Use: Speaking Effectively To Claude

**Lecture 3.1 — Interactive Mode And The Conversation Lifecycle**
Slash commands, mentions, file references, pasting images, and how the interactive session shapes the agent's behavior. Source: `interactive-mode.md`.

**Lecture 3.2 — Full-Screen Mode And When To Use It**
The full-screen experience, panel layout, and the workflows it accelerates. Source: `fullscreen.md`.

**Lecture 3.3 — Keybindings And Terminal Behavior**
The default keymap, custom bindings, multi-line input, chord shortcuts. Sources: `keybindings.md`, `terminal-config.md`.

**Lecture 3.4 — Voice Dictation As An Input Channel**
Talking to Claude versus typing — when dictation outperforms typing for a Nuxt or SvelteKit screen-share session. Source: `voice-dictation.md`.

**Lecture 3.5 — Output Styles And The Status Line**
How to shape what Claude shows you, and how to use the status line as a glanceable signal of your session state. Sources: `output-styles.md`, `statusline.md`.

**Lecture 3.6 — Fast Mode**
What changes under the hood with Opus 4.6 fast mode, when it shines, and when not to use it. Source: `fast-mode.md`.

**Lecture 3.7 — Best Practices: How Senior Engineers Actually Prompt**
A condensation of the official best-practices guide, oriented toward back-end Python, ORM-heavy work, and SSR-front-end debugging. Sources: `best-practices.md`, `common-workflows.md`.

---

## MODULE 4 — The CLI And Command Surface

**Lecture 4.1 — The CLI Reference, Cover To Cover**
Every flag, argument, and subcommand worth knowing — focusing on the ones that show up in real Python and SvelteKit workflows. Source: `cli-reference.md`.

**Lecture 4.2 — Slash Commands**
The built-in commands, what each one does, and how to chain them inside a real refactor. Source: `commands.md`.

**Lecture 4.3 — Headless And Non-Interactive Modes**
Running Claude Code from a shell script, a Makefile, or a `package.json` task. Source: `headless.md`.

**Lecture 4.4 — Debugging Your Configuration**
Reading effective settings, tracing where a config value came from, and resolving contradictions. Source: `debug-your-config.md`.

---

## MODULE 5 — Context, Memory, And Project Awareness

**Lecture 5.1 — CLAUDE.md As The Project's Constitution**
Writing a CLAUDE.md file at the repository root, at sub-package level, and globally — what belongs in each, with a worked example for a FastAPI plus Nuxt monorepo. Source: `memory.md`.

**Lecture 5.2 — The Context Window: Tokens, Compaction, And Decay**
How Claude decides what to keep, what to summarize, and what to drop — and how that shapes the way you should sequence a session. Source: `context-window.md`.

**Lecture 5.3 — The Claude Directory: Your Local State**
Walking through the on-disk folder where Claude Code keeps your sessions, settings, hooks, skills, and plugins. Source: `claude-directory.md`.

**Lecture 5.4 — Checkpointing And Session Recovery**
How file checkpointing lets you roll back risky changes, and how sessions can be paused and resumed. Sources: `checkpointing.md`, `agent-sdk__file-checkpointing.md`, `agent-sdk__sessions.md`.

---

## MODULE 6 — Tools, MCP, And External Integrations

**Lecture 6.1 — The Built-In Tool Reference**
Read, Write, Edit, Bash, Glob, Grep, WebFetch — what each tool can and cannot do, and when Claude reaches for them. Source: `tools-reference.md`.

**Lecture 6.2 — Permissions: What Claude Can And Cannot Do**
The permission model, ask-versus-allow rules, and how to express durable allowlists. Sources: `permissions.md`, `permission-modes.md`.

**Lecture 6.3 — Sandboxing And Safe Execution**
How sandbox mode restricts file system and network access, and how to use it for risky generated code. Source: `sandboxing.md`.

**Lecture 6.4 — MCP, Model Context Protocol: Conceptual Foundation**
Why MCP exists, what an MCP server is, and where it fits in the agentic loop. Source: `mcp.md`.

**Lecture 6.5 — Wiring Up MCP Servers For Real Work**
Connecting Claude Code to a Postgres database, a Slack workspace, or a browser controller — examples relevant to a Python data pipeline or a Nuxt back-office app. Source: `mcp.md`.

**Lecture 6.6 — Computer Use As A Tool**
Driving a browser, taking screenshots, and clicking through a Svelte app for end-to-end testing. Source: `computer-use.md`.

**Lecture 6.7 — Third-Party Provider Integration**
Routing Claude Code through a custom provider, including the implications for cost and data. Source: `third-party-integrations.md`.

---

## MODULE 7 — Extensibility: Skills, Subagents, Hooks, Plugins

**Lecture 7.1 — Choosing The Right Extension Point**
The decision tree from `features-overview.md`: when to reach for CLAUDE.md versus a skill, a subagent, an MCP server, a hook, or a plugin. Source: `features-overview.md`.

**Lecture 7.2 — Skills: The Most Flexible Extension**
Writing reference skills and action skills; user-invocable versus auto-invoked; namespacing in plugins. Source: `skills.md`.

**Lecture 7.3 — Subagents And Context Isolation**
When subagents preserve your main context, when they waste tokens, and how to brief one effectively for a Python migration audit. Source: `sub-agents.md`.

**Lecture 7.4 — Hooks: Foundations**
The hook lifecycle, the event surface, and the four hook payload types — script, HTTP request, prompt, subagent. Source: `hooks-guide.md`.

**Lecture 7.5 — Hooks: The Complete Reference**
A deep tour of every event Claude Code fires, with worked examples for linting on save and gating commits. Source: `hooks.md`.

**Lecture 7.6 — Plugins And The Packaging Layer**
Packaging skills, hooks, subagents, and MCP into a single installable unit, with namespacing. Source: `plugins.md`.

**Lecture 7.7 — The Plugin Reference In Depth**
Manifest format, lifecycle, dependencies, and shadowing semantics. Sources: `plugins-reference.md`, `plugin-dependencies.md`.

**Lecture 7.8 — Marketplaces And Distributing Plugins**
Publishing to a marketplace, discovery patterns, and trust models. Sources: `plugin-marketplaces.md`, `discover-plugins.md`.

---

## MODULE 8 — Configuration In Depth

**Lecture 8.1 — The Settings File End To End**
Every key in `settings.json` and `settings.local.json`, including their precedence rules. Source: `settings.md`.

**Lecture 8.2 — Environment Variables As A Surface**
Every documented environment variable, with the ones a Python or Node developer reaches for most. Source: `env-vars.md`.

**Lecture 8.3 — Model Selection And Configuration**
Choosing Opus, Sonnet, or Haiku per task; configuring the default; per-skill or per-subagent overrides. Source: `model-config.md`.

**Lecture 8.4 — Auto Mode And Automation Boundaries**
How auto mode changes the agent's risk threshold and which workflows it suits. Source: `auto-mode-config.md`.

**Lecture 8.5 — Network Configuration And Proxies**
Corporate proxies, certificate trust stores, and air-gapped environments. Source: `network-config.md`.

**Lecture 8.6 — Server-Managed Settings**
How an enterprise admin pushes configuration to many developers at once. Source: `server-managed-settings.md`.

---

## MODULE 9 — Code Review, Planning, And Higher-Order Workflows

**Lecture 9.1 — The Code Review Workflow**
Running review on pending changes, on a branch, or on a pull request, with notes on Python style enforcement and Svelte component review. Source: `code-review.md`.

**Lecture 9.2 — Ultrareview And Ultraplan**
The multi-agent review and planning commands, and where they fit between local work and team review. Sources: `ultrareview.md`, `ultraplan.md`.

**Lecture 9.3 — Agent Teams**
Coordinating multiple Claude Code sessions, with channels and peer-to-peer messaging for parallel research. Source: `agent-teams.md`.

**Lecture 9.4 — Channels: The Communication Backbone**
Channels as the messaging primitive between agents. Sources: `channels.md`, `channels-reference.md`.

**Lecture 9.5 — Remote Control And Deep Links**
Driving Claude Code from outside — from a script, a CI job, or a clickable link. Sources: `remote-control.md`, `deep-links.md`.

---

## MODULE 10 — Automation: Routines, Scheduling, And CI/CD

**Lecture 10.1 — Routines: Scheduled Remote Agents**
Defining a cron-driven remote agent, parameterizing it, and reading its results. Source: `routines.md`.

**Lecture 10.2 — Scheduled Tasks Locally And On The Desktop**
The local scheduling primitives and their desktop equivalents. Sources: `scheduled-tasks.md`, `desktop-scheduled-tasks.md`.

**Lecture 10.3 — GitHub Actions Integration**
Running Claude Code in a GitHub Actions workflow against a Python or Nuxt repository. Source: `github-actions.md`.

**Lecture 10.4 — GitHub Enterprise Server**
Specifics of running against self-hosted GitHub. Source: `github-enterprise-server.md`.

**Lecture 10.5 — GitLab CI/CD Integration**
Same idea, but for GitLab pipelines. Source: `gitlab-ci-cd.md`.

**Lecture 10.6 — Slack As A Surface**
Wiring Claude Code into a Slack workspace for stand-up summaries or pull request triage. Source: `slack.md`.

---

## MODULE 11 — Enterprise, Cloud Providers, And Operating At Scale

**Lecture 11.1 — Admin Setup For An Engineering Organization**
Rolling out Claude Code to a team — provisioning, identity, governance. Source: `admin-setup.md`.

**Lecture 11.2 — Routing Through Amazon Bedrock**
Configuring Claude Code on Bedrock, with notes on cost and region. Source: `amazon-bedrock.md`.

**Lecture 11.3 — Routing Through Google Vertex AI**
The Vertex equivalent. Source: `google-vertex-ai.md`.

**Lecture 11.4 — Microsoft Foundry**
The Microsoft cloud routing path. Source: `microsoft-foundry.md`.

**Lecture 11.5 — Running Behind An LLM Gateway**
Putting a gateway in front of Claude Code for centralized control. Source: `llm-gateway.md`.

**Lecture 11.6 — Analytics And Monitoring Usage**
Reading the analytics dashboard, understanding which numbers signal a healthy rollout. Sources: `analytics.md`, `monitoring-usage.md`.

**Lecture 11.7 — Cost Awareness And Controls**
The pricing model and where the levers are. Source: `costs.md`.

**Lecture 11.8 — Security, Data Usage, And Compliance**
Permissions at the org level, data residency, retention. Sources: `security.md`, `data-usage.md`, `zero-data-retention.md`, `legal-and-compliance.md`.

**Lecture 11.9 — Championing Claude Code Internally**
The materials Anthropic publishes for advocates inside larger companies. Sources: `champion-kit.md`, `communications-kit.md`.

---

## MODULE 12 — The Claude Agent SDK: Building Your Own Agents

**Lecture 12.1 — Why The SDK Exists And When To Reach For It**
The conceptual difference between using Claude Code and building on top of its engine. Source: `agent-sdk__overview.md`.

**Lecture 12.2 — Quickstart In Python**
A working Python agent in under fifty lines, oriented toward a Python developer's existing toolkit. Sources: `agent-sdk__quickstart.md`, `agent-sdk__python.md`.

**Lecture 12.3 — Quickstart In TypeScript**
The TypeScript equivalent, with the V2 preview signaled where relevant. Sources: `agent-sdk__typescript.md`, `agent-sdk__typescript-v2-preview.md`.

**Lecture 12.4 — Streaming Output Versus Single-Mode Responses**
The two execution shapes, when each one fits, and what your application code looks like. Sources: `agent-sdk__streaming-output.md`, `agent-sdk__streaming-vs-single-mode.md`.

**Lecture 12.5 — Modifying System Prompts**
The system prompt as a design surface; how to constrain or expand the agent. Source: `agent-sdk__modifying-system-prompts.md`.

**Lecture 12.6 — Custom Tools In The SDK**
Defining your own tools, with a worked example of a Python project running a custom database tool. Source: `agent-sdk__custom-tools.md`.

**Lecture 12.7 — Structured Outputs**
Getting JSON-shaped results out of an agent for downstream code. Source: `agent-sdk__structured-outputs.md`.

**Lecture 12.8 — User Input Handling**
Interactive prompting, mid-run questions, multi-step input forms. Source: `agent-sdk__user-input.md`.

**Lecture 12.9 — Tool Search And Deferred Tool Loading**
Letting an agent fetch its own tool schemas on demand — relevant for keeping the prompt small. Source: `agent-sdk__tool-search.md`.

**Lecture 12.10 — Slash Commands In The SDK**
Surfacing user-invocable commands inside an SDK-built agent. Source: `agent-sdk__slash-commands.md`.

**Lecture 12.11 — Skills In The SDK**
Reusing the skill format you learned in Module 7 inside a custom agent. Source: `agent-sdk__skills.md`.

**Lecture 12.12 — Subagents In The SDK**
Spawning isolated workers from your own application. Source: `agent-sdk__subagents.md`.

**Lecture 12.13 — Plugins In The SDK**
Installing and loading plugins programmatically. Source: `agent-sdk__plugins.md`.

**Lecture 12.14 — Hooks In The SDK**
Programmatic hook registration, advanced patterns. Source: `agent-sdk__hooks.md`.

**Lecture 12.15 — MCP From The SDK**
Mounting MCP servers from code, including for a Python data application. Source: `agent-sdk__mcp.md`.

**Lecture 12.16 — File Checkpointing Programmatically**
Reading and restoring checkpoints from inside your application. Source: `agent-sdk__file-checkpointing.md`.

**Lecture 12.17 — Todo Tracking And Long Tasks**
Built-in todo state, how it integrates with the UI, and how to surface it in your own front end. Source: `agent-sdk__todo-tracking.md`.

**Lecture 12.18 — Sessions As First-Class Objects**
Resuming, branching, replaying, archiving sessions. Source: `agent-sdk__sessions.md`.

**Lecture 12.19 — Observability For SDK Agents**
Tracing, logs, structured events, integration with existing observability stacks. Source: `agent-sdk__observability.md`.

**Lecture 12.20 — Cost Tracking In The SDK**
Counting tokens by run, by feature, and by user. Source: `agent-sdk__cost-tracking.md`.

**Lecture 12.21 — Permissions In The SDK**
The programmatic equivalent of the permissions surface from Module 6. Source: `agent-sdk__permissions.md`.

**Lecture 12.22 — Inheriting Claude Code Features Inside Your Agent**
What you get for free when you build on top of the SDK. Source: `agent-sdk__claude-code-features.md`.

**Lecture 12.23 — Hosting And Operating An SDK Agent**
Production hosting patterns, runtime requirements, scaling. Source: `agent-sdk__hosting.md`.

**Lecture 12.24 — Secure Deployment**
Hardening an agent for production, with checklist-style coverage. Source: `agent-sdk__secure-deployment.md`.

**Lecture 12.25 — Migrating Between SDK Versions**
The breaking-change map and how to upgrade. Source: `agent-sdk__migration-guide.md`.

---

## MODULE 13 — Errors, Operational Hygiene, And Staying Current

**Lecture 13.1 — The Errors Reference**
Common errors, what they really mean, and how to fix them. Source: `errors.md`.

**Lecture 13.2 — Troubleshooting Sessions In The Wild**
A playbook for diagnosing slow, stuck, or confused sessions. Source: `troubleshooting.md`.

**Lecture 13.3 — Staying Current: The Changelog And What's New**
How to read the weekly notes and decide what changes affect your workflow. Sources: `whats-new.md`, the weekly `whats-new__2026-w*.md` files, `changelog.md`.

---

## Closing Lecture — The Mental Model Of An Advanced User

A synthesis: when to reach for which feature, how to compose them, and how to recognize the moment when you should stop typing and start writing a plugin instead. Pulls from `features-overview.md`, `best-practices.md`, and `common-workflows.md`.

---

**Total: 13 modules, 90 lectures.** Each lecture is anchored to one or more files from `/Users/techton/lechton/research-code/claude-code-docs/docs/`.
