# Lecture 2 — Context Engineering: CLAUDE.md, The Context Window, And The Claude Directory

*Approximate spoken duration: sixty-five to seventy-five minutes.*

---

## Opening — The Single Most Underrated Skill

In the previous lecture, we built a mental model of Claude Code as a loop — a model reasoning, calling tools, observing results, and adjusting course until a task is done. We saw that the loop is powered by two engines: the model and the tools. And we noted, in passing, that around that loop sits a working memory called the context window, and that what lives in the context window at any given moment is the single most consequential variable in how the loop behaves.

I want to begin this lecture by sharpening that claim. Because if you only take one thing away from these sixty-some minutes, it should be this: *the quality of your Claude Code work is bounded, almost entirely, by the quality of your context engineering*. Not by the model. Not by the tools. Not by your prompting craft. By the structure of what Claude knows, where it lives on your disk, how it loads, and how it survives the entropy of a long session.

When experienced users of this tool describe their workflows, they almost never say things like, "I really know how to phrase my prompts." They say things like, "I have a tight CLAUDE.md file." They say, "I split my conventions into path-scoped rules so they only load when needed." They say, "I keep an eye on my context window with the slash-context command." They say, "I know exactly what survives compaction and what doesn't." The advanced user is, almost without exception, a context engineer first and a prompter second.

So that is what we are going to spend this hour doing. We are going to take apart the three layers of state that, together, constitute the context engineering surface of Claude Code. Layer one: CLAUDE dot md and the memory system you write for the model. Layer two: the context window itself, the live token budget that fills and compacts as you work. Layer three: the dot-claude directory, the on-disk folder where every piece of this state — your instructions, your settings, your skills, your subagents, your sessions, your auto memory — actually lives.

Three layers. One subject. By the end, you will be able to look at any project on your disk and read its context surface the way you read its source code.

---

## Section One — The Three Layers At A Glance

Let me draw the three layers for you before we dive into any one of them, because the geometry of how they relate is what makes the whole picture coherent.

The first layer is what I will call the *authored layer*. This is everything you, the human engineer, write down for Claude to read. Project conventions. Personal preferences. Architectural rules. Build commands. Coding standards. The authored layer's primary surface is the file called CLAUDE dot md, which lives at the root of your project, plus a family of related files: CLAUDE dot local dot md for your private overrides, the dot-claude slash rules folder for topic-scoped or path-scoped instructions, and other CLAUDE dot md files at the user level or the organizational level. You write these. You commit most of them to source control. Your teammates read them. Claude reads them.

The second layer is what I will call the *live layer*. This is the context window itself — the working memory of a single session as it actually runs. Everything in the authored layer eventually lands in the live layer at session start. But the live layer is much bigger than just the authored layer. It also contains the system prompt, your auto memory, the environment information, the MCP tool listings, the skill descriptions, your prompts, Claude's responses, every tool call and every tool result. It is the moving river of tokens that flows through the model with every turn. It is also finite. It has a maximum size, traditionally around two hundred thousand tokens, and when it fills, it compacts. Managing the live layer is the moment-to-moment art of context engineering.

The third layer is what I will call the *disk layer*. This is the on-disk folder where Claude Code keeps every persistent piece of state. There are two locations for this folder. There is a project-scoped folder named dot-claude that sits at the root of your project, and there is a user-scoped folder named dot-claude that sits inside your home directory. Inside each of those folders live your settings, your hooks, your skills, your subagents, your rules, your output styles. Inside the user-scoped folder there is also a sub-folder called projects, and that is where Claude Code stores per-session transcripts, file-edit snapshots, prompt history, and auto memory. The disk layer is where everything goes when it is not in the live layer.

So we have authored, live, and disk. Three layers. They cooperate. The disk layer holds the authored layer between sessions; the live layer is what flows through the model when a session is running; and what makes its way from disk into the live layer — and back out, in the case of auto memory — is precisely the surface a power user has to master.

Let us take them one at a time.

---

## PART ONE — CLAUDE.md AND THE MEMORY SYSTEM

### Section Two — What CLAUDE.md Is, And What It Is Not

The most important file in your relationship with Claude Code is named, in capital letters, CLAUDE dot md. Five capital letters — C, L, A, U, D, E — then a period, then the lowercase m and d, which is the conventional extension for a markdown text file. That file, placed at the root of your project, is the single highest-leverage piece of context engineering you can do.

CLAUDE dot md is a markdown file that you write. It is loaded into the context window at the start of every single session in this project. Every time you launch Claude from this directory, the contents of that file are injected, in full, into the conversation, as a user message that follows the system prompt. Claude reads it. Claude takes it as context. Claude tries to follow it.

Now I have to be very careful here, because there is a subtle and important point that many users miss. The documentation states it plainly, and I want you to hear it: *CLAUDE.md is context, not enforced configuration*. Claude reads it and tries to follow it, but there is no guarantee of strict compliance, especially for vague or conflicting instructions. The more specific and concise your instructions, the more consistently Claude follows them. But it is guidance, not law. If you need a behaviour that *must* happen regardless of what the model decides — for example, "every commit must be signed," or "every file edit must be followed by running the linter" — you do not write that in CLAUDE dot md. You write it as a hook, which is code that runs deterministically. CLAUDE dot md shapes behaviour. Hooks enforce behaviour. Permissions and sandboxing constrain behaviour. Those are three different layers of control, and they should not be conflated.

So what goes in CLAUDE dot md? The documentation gives a clear answer. Treat CLAUDE dot md as the place you write down what you would otherwise re-explain. Add to it when Claude makes the same mistake a second time. Add to it when a code review catches something Claude should have known about this codebase. Add to it when you type the same correction or clarification into chat that you typed last session. Add to it when a new teammate would need the same context to be productive. That is the rule.

Concretely, what does that mean? It means CLAUDE dot md should contain things like: the build command, the test command, the lint command. The package manager you use — poetry, not pip; pnpm, not npm. The architectural conventions: where API handlers live, where database models live, what the directory layout means. The "always do X" rules: named exports, never default exports; tests live next to source; all API responses return a particular shape. The naming conventions. The patterns. The constraints that are real for your project but that no model could infer just from looking at the files.

What does *not* belong in CLAUDE dot md? Anything that is a multi-step procedure or only matters for one part of the codebase. Those things go in skills, which load on demand, or in path-scoped rules, which load only when Claude reads a file matching a pattern. We will come to skills and rules in a moment. The principle is: CLAUDE dot md is for facts Claude should hold in every session. Everything more specific should load on demand, because the context window is finite, and you should not be paying tokens at session start for content you only need occasionally.

### Section Three — The Four Scopes Of CLAUDE.md

CLAUDE dot md is not just one file. It is a *family* of files, scoped at four levels, and understanding the four scopes is essential.

The first scope is *managed policy*. This is for organizations. An IT or DevOps team can place a CLAUDE dot md at a system-level path — on macOS that path is in slash Library slash Application Support slash ClaudeCode; on Linux and the Windows Subsystem for Linux it is in slash etc slash claude-code; on Windows itself it is in the Program Files folder under ClaudeCode. A managed CLAUDE dot md applies to every user on the machine and cannot be overridden by individual settings. This is how an organization deploys company-wide coding standards, security policies, compliance requirements. You as a developer will rarely write a managed CLAUDE dot md, but you should know it exists, because if your machine is in a managed fleet, you may be receiving instructions you did not write.

The second scope is *project instructions*. This is the CLAUDE dot md most engineers write most often. It lives at the root of your project, either as a file literally named CLAUDE dot md at the project root, or inside the dot-claude folder at the project root as dot-claude slash CLAUDE dot md. Either location works. The choice between them is stylistic: putting it at the root makes it more visible, putting it inside dot-claude makes it less cluttered. Project CLAUDE dot md is committed to source control, so it is shared with your team. Whatever you put there, every teammate who runs Claude in this project gets too.

The third scope is *user instructions*. These are your personal preferences, applicable to every project on your machine. They live in a CLAUDE dot md file inside the dot-claude folder in your home directory — that is, the path that begins with the tilde character, followed by a slash, followed by the dot-claude folder, followed by the file. User-scoped CLAUDE dot md is for things like "keep explanations concise," "use conventional commit format," "show me the terminal command to verify the change before reporting done." Those are your preferences. They apply everywhere. They are loaded alongside the project CLAUDE dot md at the start of every session.

The fourth scope is *local instructions*. These are personal project-specific preferences that should *not* be committed. The file is named CLAUDE dot local dot md — the word CLAUDE, in capital letters, a period, the word local, a period, the file extension m-d. It lives at the project root, and you add it to your dot-gitignore file so that it stays out of source control. The local CLAUDE dot md is where you put things like your personal sandbox URL, your preferred test data, your private API key for some development service. It loads alongside the project CLAUDE dot md, but only you see it.

Now, the four scopes do not override each other in the way you might expect. They *concatenate*. When a session starts, the documentation describes the loading order precisely. Claude Code walks up the directory tree from your current working directory to the filesystem root, looking for CLAUDE dot md and CLAUDE dot local dot md files at every level. Every file it finds is loaded in full. The order is filesystem root first, your working directory last. So if you run Claude from a deeply nested folder, you might get a CLAUDE dot md from three levels up, then a CLAUDE dot md from two levels up, then a CLAUDE dot md from one level up, then the CLAUDE dot md in your current folder. Within each directory, the regular CLAUDE dot md is loaded first, and the CLAUDE dot local dot md is appended after it. So your personal notes are the last thing Claude reads at each level. The result is one long, ordered concatenation of instructions, with the most specific instructions at the bottom and the most general at the top.

There is one more subtlety. Subdirectory CLAUDE dot md files — that is, CLAUDE dot md files that live in folders *below* your current working directory — are *not* loaded at session start. They load on demand, when Claude reads a file in that subdirectory. This is enormously useful for a monorepo: each sub-package can have its own CLAUDE dot md, with package-specific instructions, and Claude only pays the token cost when it actually starts working in that package.

### Section Four — How Files Load: The Walk, Imports, And AGENTS.md

There are a few more things you need to know about how CLAUDE dot md is discovered and loaded, because each of them can save you hours of confusion when something is not behaving the way you expect.

The first is *imports*. A CLAUDE dot md file can reference other files using an at-sign syntax. If you put the at-sign followed by a path inside your CLAUDE dot md, the file at that path is expanded inline and loaded into context alongside the CLAUDE dot md that referenced it. Both relative and absolute paths work; relative paths resolve relative to the file containing the import, not your current working directory. Imports can be chained: an imported file can import another file, up to a maximum recursion depth of five hops. This is how you can build a modular set of instructions while still loading them all at session start.

The second is the AGENTS dot md convention. There is an emerging standard among coding agents to use a file named AGENTS dot md as the home of cross-tool instructions. Claude Code does *not* read AGENTS dot md directly — it reads CLAUDE dot md. But if your repository already uses AGENTS dot md for other tools like Cursor or Windsurf, you can simply create a CLAUDE dot md that imports AGENTS dot md using the at-sign syntax. That way, both tools read the same content without duplication. You can also create a symbolic link from CLAUDE dot md to AGENTS dot md, which works on macOS and Linux but requires elevated permissions on Windows. The point is: you do not have to maintain two parallel sets of instructions. One file, referenced from the other.

The third is the slash-init command. If you do not yet have a CLAUDE dot md in your project, you do not have to write it from scratch. Type the slash command slash-init at the Claude prompt and Claude will analyze your codebase and generate a starting CLAUDE dot md for you. It will discover your build commands by looking at your package dot j-s-o-n or your pyproject dot toml. It will infer test commands. It will document the project conventions it can see. If a CLAUDE dot md already exists, slash-init suggests improvements rather than overwriting it. There is also a more elaborate interactive flow you can enable by setting an environment variable, in which slash-init asks you which artifacts you want to set up — CLAUDE dot md files, skills, hooks — explores your codebase with a subagent, fills in gaps via follow-up questions, and presents a reviewable proposal before writing any files. That interactive flow is the most efficient way to bootstrap a serious project setup.

The fourth is the slash-memory command. Inside an active session, the slash command slash-memory lists all CLAUDE dot md, CLAUDE dot local dot md, and rules files currently loaded. It lets you toggle auto memory on or off, and it provides a link to open the auto memory folder. If something is not working — if Claude does not seem to be following an instruction you wrote — your first diagnostic step is to run slash-memory and verify that the file you think is loaded is actually loaded. If a file is not listed, Claude cannot see it.

### Section Five — Writing Instructions That Actually Get Followed

Now, the file existing is not the same as the file being effective. Because CLAUDE dot md is delivered as context rather than enforced configuration, *how* you write it affects how reliably Claude follows it. There are four principles. Memorize them.

The first principle is *size*. Target under two hundred lines per CLAUDE dot md file. The documentation states this explicitly. Longer files consume more context and reduce adherence. Why? Because Claude, like any reader, has a finite capacity for attention to detail. The more rules you cram in, the less faithfully each rule gets followed. If your instructions are growing past two hundred lines, that is a signal: it is time to move some of them out of CLAUDE dot md and into path-scoped rules or skills, which load only when relevant.

The second principle is *structure*. Use markdown headers and bullets to group related instructions. Claude scans markdown structure the same way human readers do. A document with clear sections — Commands, Stack, Rules, Workflow — is easier to follow than a dense wall of paragraphs. Treat your CLAUDE dot md like a piece of technical documentation, because that is exactly what it is.

The third principle is *specificity*. Write instructions that are concrete enough to verify. The documentation gives three lovely examples that I want to repeat. Do not write "format code properly." Write "use two-space indentation." Do not write "test your changes." Write "run npm test before committing." Do not write "keep files organized." Write "API handlers live in source slash api slash handlers." The pattern is the same in every case: replace a vague directive with a checkable rule. A checkable rule is one Claude can actually verify against, and it is much more likely to be followed.

The fourth principle is *consistency*. If two rules contradict each other, Claude may pick one arbitrarily. This is more common than you would think, especially in long-lived projects. You write a rule. Two months later, the convention changes. You add a new rule. You forget to remove the old one. Now your CLAUDE dot md says both. Claude does its best. Review your CLAUDE dot md periodically. Cull dead rules. Resolve contradictions. The same applies if you are working in a monorepo where multiple teams maintain CLAUDE dot md files at different levels — there is a setting called claude-m-d-excludes which lets you skip CLAUDE dot md files from other teams that are not relevant to your work, which we will return to when we discuss settings.

Now, an additional subtlety worth knowing: block-level HTML comments inside CLAUDE dot md — that is, the kind of comment that opens with a less-than-sign, an exclamation mark, two dashes, then closes with two dashes and a greater-than-sign — are stripped before the content is injected into Claude's context. Use them to leave notes for human maintainers without spending context tokens on them. Comments inside code blocks are preserved, because those are part of the example. So you can annotate your CLAUDE dot md for the next human who has to read it, without bloating Claude's view.

### Section Six — Modular Instructions With dot-claude slash rules

For projects whose instruction set has grown past what a single two-hundred-line file can comfortably hold, the documentation offers a more structured approach: the rules folder, which lives at the path dot-claude slash rules inside your project root.

The rules folder is a directory of topic-scoped markdown files. Each file covers one topic. You might have a file called testing dot md, a file called api-design dot md, a file called code-style dot md, a file called security dot md. All markdown files in the rules folder are discovered recursively, so you can organize them further into subdirectories — a frontend folder, a backend folder, a database folder, whatever your project needs.

Rules without any path frontmatter are loaded at session start with the same priority as your CLAUDE dot md. Rules *with* path frontmatter are conditional. They only apply when Claude is working with files matching the specified pattern. This is the feature that turns the rules folder from a mere organizational aid into a serious context-engineering tool.

Here is how path-scoped rules work. At the top of a rules file, you write a small block of YAML frontmatter — that is, three dashes, then some YAML, then three more dashes. Inside the YAML you write a key called paths, followed by a list of glob patterns. For example, you might write paths followed by a list containing the pattern double-star slash star dot t-s — that is the glob that matches every TypeScript file in any directory. Then in the body of the file you write your instructions: "all API endpoints must include input validation," "use the standard error response format," and so on. That rule will only load into context when Claude actually reads a TypeScript file. It costs zero tokens when Claude is working in the Python part of your codebase. It costs its tokens only when relevant.

The glob patterns are flexible. You can write double-star slash star dot t-s to match any TypeScript file. You can write src slash double-star slash star to match every file under the src directory. You can use brace expansion: src slash double-star slash star dot brace-open t-s comma t-s-x brace-close matches both TypeScript and TypeScript-React files in one pattern. You can write multiple patterns in the same frontmatter list. The matching is straightforward glob syntax.

There is a beautiful property of path-scoped rules that the documentation hints at and that I want to make explicit. They are *self-revealing*. The model does not have to decide whether a rule is relevant. The rule announces its own relevance through its paths field. When Claude reads a TypeScript file, all TypeScript-scoped rules load automatically. When Claude reads a test file, the test-scoped rules load. When Claude reads a file in the API directory, the API rules load. The matching is done by the harness, not by the model. This is why path-scoped rules are so efficient: you can have dozens of detailed rules across your codebase, and only the ones that match what Claude is actually doing right now end up consuming tokens.

You can also share rules across projects using symbolic links. If your team has a shared rules repository at, say, a folder in your home directory called shared-claude-rules, you can link an entire folder or an individual file into your project's rules directory. The harness resolves symlinks and loads them normally. Circular symlinks are detected and handled gracefully. This is how you can maintain a single source of truth for company-wide conventions without copying files between projects.

And rules can also exist at the user level. A rules folder inside dot-claude inside your home directory applies to every project on your machine. The documentation notes that user-level rules are loaded *before* project rules, which gives project rules higher priority. So your global preferences set the baseline; your project-specific rules override.

### Section Seven — The Decision Tree: CLAUDE.md, Rules, Skills, Or Hooks?

Before we leave the authored layer, I want to give you a decision tree, because four similar-looking mechanisms — CLAUDE dot md, path-scoped rules, skills, and hooks — can be confusing to choose between if you do not have a clear principle.

Here is the principle. Ask three questions, in order.

Question one: *does this instruction need to be in context every session?* If yes, it goes in CLAUDE dot md. Examples: build commands, project architecture, "always do X" rules.

Question two: *does this instruction only matter when Claude is working with certain files?* If yes, it goes in dot-claude slash rules with path frontmatter. Examples: testing conventions that only apply to test files, API conventions that only apply to API handlers, security rules that only apply to authentication code.

Question three: *is this a multi-step workflow that I want to invoke on demand?* If yes, it goes in a skill. We will spend an entire lecture on skills later. Examples: a deployment checklist, a code review walkthrough, a database migration generator.

And then a fourth question, slightly orthogonal: *does this behaviour need to happen deterministically, regardless of what the model decides?* If yes, it goes in a hook. Examples: linting after every file edit, blocking shell commands that match a dangerous pattern, archiving the transcript before compaction.

The trap people fall into is using CLAUDE dot md for everything. They write a long file with every convention, every workflow, every edge case. The file balloons. Adherence drops. Performance degrades. The discipline is: keep CLAUDE dot md for the always-on layer. Push everything else outward into the layer where it most efficiently belongs.

### Section Eight — Auto Memory: Claude's Notes To Itself

We have been talking about CLAUDE dot md, which is what you write for Claude. There is a complementary mechanism, called auto memory, which is what Claude writes for itself. Together they constitute the two halves of the memory system.

Auto memory is, by default, on. Each project — meaning each git repository, or each directory if you are outside a git repository — gets its own memory folder, stored inside the dot-claude folder in your home directory under the projects subfolder, then a subfolder named after the project. Inside that folder lives a file called MEMORY dot md — written in capital letters, M-E-M-O-R-Y, period, m-d. MEMORY dot md is an index: a short, structured list of notes Claude has decided are worth keeping for this project.

Claude does not save something every session. The documentation is clear about this. Claude decides what is worth remembering based on whether the information would be useful in a future conversation. When you correct Claude, when you teach it a project-specific quirk, when something surprising happens — the model writes a note. Those notes accumulate. When MEMORY dot md grows long, Claude splits content out into topic files in the same folder: a debugging dot md, an architecture dot md, an api-conventions dot md. The MEMORY dot md file then becomes a brief index pointing to those topic files.

At the start of every session, the first two hundred lines of MEMORY dot md, or the first twenty-five kilobytes, whichever comes first, are loaded into context. Content beyond that threshold is not loaded at session start. Topic files like debugging dot md or architecture dot md are not loaded at startup either; Claude reads them on demand when it needs the information. This is how auto memory scales: the index is always in context, the details are always one tool call away.

A few subtleties matter here. First, auto memory is *per repository*. All worktrees and subdirectories of the same git repository share one auto memory directory. This is a feature: it means your work on a feature branch and your work on main share Claude's accumulated knowledge of the project. Second, auto memory is *machine-local*. Files are not shared across machines or cloud environments. If you work on the same project from two laptops, each one has its own auto memory; they do not synchronize. Third, you can change where auto memory lives by setting an option called auto-memory-directory in your user settings, with one important constraint: the value must be an absolute path, and it cannot be overridden from project-level settings. This is a security measure: a cloned repository could otherwise redirect auto memory writes to a sensitive location on your disk. So auto-memory-directory is accepted only from policy and user settings.

You can audit and edit your auto memory at any time. Run slash-memory and it shows you the loaded files, including a link to the auto memory folder. The files are plain markdown. You can edit them, delete them, or copy them between machines. If you do not want auto memory at all, you can disable it: set the setting auto-memory-enabled to false in your project settings, or set the environment variable CLAUDE underscore CODE underscore DISABLE underscore AUTO underscore MEMORY to one.

And here is a beautiful practical pattern: when you tell Claude in conversation to remember something — "always use poetry, not pip," or "the API tests require a local Redis instance" — Claude saves it to auto memory. So auto memory becomes a kind of conversational memory. You teach Claude something once; Claude records it; future sessions begin already knowing it. The line between you and Claude as authors of the memory layer becomes pleasingly blurred.

There is one more relevant detail. Subagents can have their own auto memory. If a subagent definition has a memory field in its frontmatter, the subagent maintains a separate memory directory, distinct from the main session's memory. We will return to this when we discuss subagents. The point for now is: memory is a hierarchical concept. You have user memory in the home directory, project memory keyed by repository, and per-subagent memory keyed by the subagent's role.

### Section Nine — Troubleshooting The Authored Layer

Three common failures plague the authored layer. Let me walk you through them, because the solutions are not always obvious.

The first failure is: Claude is not following my CLAUDE dot md. The instructions are right there in the file. The slash-memory command confirms the file is loaded. But Claude keeps doing the wrong thing. The diagnostic steps, in order, are: verify the file is loaded with slash-memory; check that the relevant CLAUDE dot md is in a location that gets loaded for your session — remember the directory walk; make instructions more specific, because vague instructions get followed unreliably; look for conflicting instructions across files in the hierarchy. And there is one more thing to consider, which the documentation states bluntly: CLAUDE dot md is delivered as a user message after the system prompt, not as part of the system prompt itself. Claude reads it and tries to follow it, but there is no hard enforcement. If an instruction *must* run at a specific point — before every commit, after each file edit — you write a hook, not a CLAUDE dot md rule. There is also a feature called append-system-prompt, available as a CLI flag, which lets you inject text into the system prompt itself; that gives you stronger adherence at the cost of having to pass the flag every invocation.

The second failure is: my CLAUDE dot md is too large. The file has grown past two hundred lines, maybe past five hundred lines. Adherence is dropping. Context costs are rising. The solution, as we have discussed, is to move content out. Move path-scoped rules into dot-claude slash rules with paths frontmatter. Move multi-step workflows into skills. Move deterministic policies into hooks. Trim the CLAUDE dot md down to the always-on essentials. The at-sign import syntax can help with organization, but it does *not* reduce context, because imported files still load at launch. Splitting an oversized CLAUDE dot md into three at-sign-imported files of the same total size gives you organization but not efficiency. To get efficiency, you have to convert content to mechanisms that load lazily.

The third failure is: instructions seem lost after running slash-compact. This is the most important one to understand. Project-root CLAUDE dot md survives compaction. After compaction, Claude re-reads it from disk and re-injects it into the session. Auto memory, also, is re-injected. But nested CLAUDE dot md files in subdirectories are *not* automatically re-injected after compaction — they reload the next time Claude reads a file in that subdirectory. Path-scoped rules are similar: they only reload when their trigger file is next read. So if you give Claude an instruction in conversation, and then compaction happens, the instruction is part of the conversation that just got summarized, and it may be gone. The rule is: anything important must live in the durable layer, not in conversation. We are going to make this point again, more deeply, when we get to compaction in Part Two of this lecture.

---

## PART TWO — THE CONTEXT WINDOW

### Section Ten — What The Context Window Actually Holds

Let us now zoom in on the live layer. The context window is the working memory of one session. At any given moment it is some number of tokens, somewhere between zero and the model's limit, which for current Claude models is around two hundred thousand tokens. Everything Claude knows about your session lives inside that window.

I want to walk you through what is actually there, in order of when it arrives, because if you have ever wondered "what is consuming my context?" the answer is some combination of the items I am about to list.

Before you type your first prompt, before the loop even begins, the context window already contains several layers of preloaded content. There is the system prompt: a few thousand tokens of core instructions to Claude about behaviour, tool use, response formatting. You never see it. It is always there. There is auto memory: the first two hundred lines or twenty-five kilobytes of your MEMORY dot md, the notes Claude has written for itself across past sessions in this project. There is environment information: your working directory, your platform, your shell, your OS version, whether you are in a git repository. If you are in a git repository, your current branch, your git status, and your recent commits load as a separate block at the very end of the system prompt — so Claude always knows where you are in your version-control history. There is the MCP tool listing: the names of every tool available from every connected MCP server, plus the schema details of any MCP servers you have eagerly loaded. There are skill descriptions: a one-line summary of each available skill, so Claude knows what it can invoke; the full content of each skill is deferred until the skill is actually used. There is your global CLAUDE dot md, from the home directory dot-claude folder. There is your project CLAUDE dot md, from the project root or from the project's dot-claude folder. There is any unscoped rules content from your dot-claude slash rules folders.

All of that loads before you type a single character.

Then you type your prompt. The prompt enters context — typically a few dozen to a few hundred tokens. Now Claude begins to work. Every action Claude takes adds content to the context window.

When Claude reads a file with the Read tool, the entire file contents enter context. Large files consume hundreds or thousands of tokens. The documentation gives a representative example: a typical authentication source file might be twenty-four hundred tokens, a token-utility file might be eleven hundred tokens, a middleware file might be eighteen hundred tokens. By the time Claude has read four or five files investigating a bug, you have spent perhaps ten thousand tokens.

When Claude reads a file in a directory that has a path-scoped rule, the rule loads alongside it. A rule with paths matching the API directory loads when Claude reads an API file. You see a brief notice in your terminal — something like "Loaded dot-claude slash rules slash api-conventions dot md" — but the rule content itself, perhaps a few hundred tokens, enters context silently.

When Claude runs a shell command with the Bash tool, the command and its output enter context. If you run a test suite that prints a lot of output, that output enters context. If you run a verbose command, that verbose output enters context.

When Claude edits a file, the edit operation itself — the old contents, the new contents, the diff — enters context. Smaller, but still real.

When a hook fires, the hook's output can enter context. There is a particular field — additional context inside hook-specific output — that the hook can populate, and that field enters Claude's context. Plain standard output from a hook with exit code zero does *not* enter context; it goes to a debug log. Exit code two surfaces standard error to Claude. This distinction matters when you start writing hooks, which we will cover in detail in Lecture 8.

Claude's own responses — every word of text Claude writes — also enter context. Every turn. They accumulate.

By the time you have had a serious conversation, with a dozen file reads and a half-dozen tool runs and a few exchanges of analysis, your context window can easily be at thirty, forty, fifty thousand tokens. Long sessions can approach a hundred thousand. Even longer sessions, or sessions with many MCP servers and large files, can hit the limit.

### Section Eleven — Inspecting And Diagnosing Context With slash-context

How do you know what is in your context window right now? You run the slash command slash-context. This is one of the most important commands in your toolkit, and most users do not use it nearly enough.

Slash-context produces a breakdown of your current context usage by category. It will tell you how many tokens are in your conversation, how many are in CLAUDE dot md, how many are in MCP tool schemas, how many are in skill descriptions, how many are in file reads, how many are in tool outputs. It is the X-ray of your session.

Run it when a session starts to feel sluggish. Run it before a long task to know how much budget you have. Run it after compaction to see what was preserved. Run it when you are debugging why a particular instruction is not being followed and you suspect the file you wanted may not have loaded — although for that, slash-memory is the more targeted tool.

There is a related command, slash-mcp, which shows the per-server cost of each MCP connection. If one MCP server is consuming a quarter of your context just by being connected, slash-mcp will tell you. Then you have a decision to make: disable the server, switch it to tool-search mode, or accept the cost.

### Section Twelve — Compaction: How The Window Survives Filling Up

Now we come to the most operationally consequential part of the live layer: compaction.

The context window has a finite size. As you work, it fills. At some point, it will reach its limit. The harness handles this through automatic compaction.

Compaction proceeds in stages. The first stage is opportunistic: the harness clears older tool outputs first. The reasoning is that the *results* of a tool call from twenty turns ago are usually less critical than the *decisions* that were made based on them. So those bulky results get cleared. This often frees enough space to keep going.

If clearing tool outputs is not enough, the harness then summarizes older portions of the conversation. It replaces a long stretch of messages — your prompts, Claude's responses, the tool calls and results — with a much shorter structured summary. The summary keeps: your requests and intent, key technical concepts discussed, files examined or modified with important code snippets, errors and how they were fixed, pending tasks, current work. It drops the verbatim transcript: full tool outputs, intermediate reasoning, the exact code Claude saw.

After compaction, the conversation history is shorter — much shorter — but the *startup content* is reloaded. This is the key fact. Let me make it precise, because it is the most important table in this entire lecture. After compaction, here is what happens to each piece of context.

The system prompt and the output style are unchanged, because they are not part of message history. They sit outside the compaction zone.

Your project-root CLAUDE dot md is re-injected from disk. Same for any unscoped rules. The harness re-reads them.

Your auto memory MEMORY dot md is re-injected from disk. The harness re-reads the index.

Rules with path frontmatter are *lost* until a matching file is read again. They are part of message history, so they get summarized away. They reload when Claude next reads a file matching their paths.

Nested CLAUDE dot md files in subdirectories are likewise lost until a file in that subdirectory is read again.

Skill bodies that you actually invoked during the session are re-injected, but they are capped at five thousand tokens per skill and twenty-five thousand tokens total, with the oldest invoked skills dropped first if the total budget is exceeded. Truncation keeps the start of the file, so the most important instructions should be near the top of your skill markdown.

Hooks are not in context at all — they run as code outside the context window. So they are unaffected by compaction.

Memorize this. It is the survival guide of the live layer.

The corollary, which I stated earlier and want to repeat now with the full weight it deserves: *anything you tell Claude only in chat may not survive compaction*. If you spent ten minutes early in a session explaining a constraint, and an hour later compaction happens, that explanation lives only in a summary now. Claude has the gist. Claude does not have the verbatim. If the constraint matters, it must live in the durable layer — in CLAUDE dot md, in a rule, in a skill, in a hook. The durable layer is what crosses the compaction boundary intact.

### Section Thirteen — Controlling Compaction

You have several controls over compaction. None of them are magical, but together they make a real difference.

The first control is summarization instructions inside your CLAUDE dot md. The compactor reads CLAUDE dot md like any other context, so you can include a section that tells the compactor what to preserve when it summarizes. The section header is not magic; you do not have to call it anything specific. The compactor matches on intent, not on a magic string. So you might write a section called Summary Instructions, and inside it you say: "When summarizing this conversation, always preserve the current task objective and acceptance criteria, file paths that have been read or modified, test results and error messages, decisions made and the reasoning behind them." That guidance shapes how the compactor decides what to keep. It is a small thing, but for long sessions it is a real lever.

The second control is the pre-compact hook. We will get to hooks in detail in their own lecture, but here is the relevant fact: there is a hook event called PreCompact that fires before compaction occurs. You can wire it to run custom logic — typically, to archive the full transcript somewhere safe before the harness summarizes it away. The hook receives a trigger field telling you whether the compaction was manual or automatic. This is the hook to write if you ever want to be able to look back at a session's full history after compaction has run.

The third control is manual compaction. You can run the slash command slash-compact yourself, at any moment, to trigger compaction on demand. You can pass it a focus: slash-compact followed by the phrase "focus on the API changes" tells the compactor what to retain relative to what to drop. Run slash-compact before starting a major new task in a long session, and you get to choose what survives, instead of letting an automatic compaction decide for you.

There is also a failure mode worth knowing about. If a single file or tool output is so large that the context window refills immediately after each summary — for example, if you tried to read a hundred-thousand-line log file — the harness eventually stops auto-compacting and shows an error instead of looping forever. The documentation calls this the thrashing error. If you hit it, you need to break up whatever you were trying to load, or delegate the large input to a subagent, which brings us neatly to the next topic.

### Section Fourteen — Context-Saving Mechanisms: Subagents, Skills, MCP Tool Search

Three features in Claude Code exist explicitly to keep your context window lean. Each one of them deserves its own lecture later in this series, but you cannot talk seriously about context engineering without naming them now.

The first is subagents. A subagent is a delegated worker that runs in its own fresh context window. When the main session spawns a subagent, that subagent starts with no conversation history from the main session — though it does load its own system prompt, its own copy of CLAUDE dot md, the same MCP and skill setup, and optionally its own auto memory if it has the memory frontmatter field configured. The subagent does its work. When done, it returns a single summary message to the main conversation. Only that summary lands back in your main context.

The documentation gives a beautiful concrete example. A subagent reads six thousand one hundred tokens of files, processes them, and produces a four-hundred-and-twenty-token result. The main session gets back the four hundred and twenty tokens. The six thousand one hundred tokens of file content stayed in the subagent's context. That is the savings. For research-heavy tasks — anything where Claude has to read many files just to understand the situation — subagents are essential. They turn an exploration that would otherwise consume your entire context window into a single short summary in your main thread.

The second is skills. Skills are loaded lazily. At session start, Claude sees only a short description of each available skill — a single line or two per skill. The full content of a skill only loads when the skill is actually used. So having ten available skills costs you ten short descriptions, not ten full skill bodies. And there is a further refinement: skills with a frontmatter field called disable-model-invocation set to true do not even appear in the skill index at startup. They cost zero context until you invoke them by name. Use that field for skills with side effects — committing, deploying, sending messages — that you do not want Claude to invoke on its own.

The third is MCP tool search. By default, when you connect an MCP server, its full set of tool schemas would normally load into context at startup. For large MCP servers, that can be expensive. MCP tool search is the mechanism that defers those schemas. Only the tool names load at startup. The full schema of any individual tool loads on demand, when Claude decides to use it. There is an environment variable called ENABLE underscore TOOL underscore SEARCH which controls this behaviour. Set it to auto and the harness eagerly loads schemas when they fit within ten percent of the context window; set it to false and you load everything; the default is the deferred behaviour.

Each of these — subagents, lazy-loaded skills, MCP tool search — is a way to *not* spend context until you need it. The mature context engineer uses all three.

---

## PART THREE — THE dot-claude DIRECTORY

### Section Fifteen — The Two Locations: Project And Home

The third layer is the disk layer: the on-disk folder where every persistent piece of state lives. The folder is named dot-claude — that is, a folder whose name is a single period followed by the word claude, lowercase. It exists in two locations.

The first location is at the root of your project. The path is just dot-claude, relative to your project root. This is the *project-scoped* dot-claude folder. Most of what lives here is committed to source control and shared with your team.

The second location is inside your home directory. The path is the tilde character, then a slash, then dot-claude. This is the *user-scoped* dot-claude folder. Everything here is yours alone, never committed, applies across every project on your machine.

There is a beautiful symmetry between the two locations. Many of the same subfolders exist in both, with the same names, doing the same things — but at different scopes. A skill in your project dot-claude slash skills folder is shared with your team and available only in that project. A skill in your home dot-claude slash skills folder is yours alone and available in every project. The structure mirrors. The scope differs.

Let me walk you through each location.

### Section Sixteen — The Project dot-claude Folder

At your project root, alongside files like package dot j-s-o-n or pyproject dot toml or README dot md, there is a folder named dot-claude. Inside that folder, you will typically find some subset of the following.

There is settings dot j-s-o-n. This is the central configuration file for the project. It controls permissions, hooks, environment variables, the model used in this project, the status line, the output style, and more. We will spend an entire lecture on settings later in this series. The crucial distinction from CLAUDE dot md is this: settings are *enforced*. CLAUDE dot md is guidance Claude tries to follow. Settings are configuration the harness applies whether Claude likes it or not. Permissions in settings dot j-s-o-n actually block tool calls. Hooks in settings dot j-s-o-n actually run. CLAUDE dot md says "please do X"; settings say "X is what happens."

There is settings dot local dot j-s-o-n. Same schema as settings dot j-s-o-n, but personal — automatically gitignored. This is where you put settings that should not be shared with the team: a permission you want for yourself, a hook that fits your workflow but not the team's, a Docker permission that the team config does not include. The first time Claude Code writes one of these, it also adds the pattern to your global git ignore file so that it stays out of source control automatically.

There is a folder called rules. We have discussed this. It holds your topic-scoped instruction files, optionally gated by path frontmatter. We will not repeat what we covered earlier.

There is a folder called skills. Each skill is a sub-folder with a SKILL dot md file inside it, plus any supporting files the skill needs. The folder name becomes the slash command. So a skill in the folder dot-claude slash skills slash deploy slash SKILL dot md creates the slash command slash-deploy. Skills can bundle reference docs, templates, scripts. They can accept arguments. They can be configured to be user-only or model-invocable. We will spend a whole lecture on skills.

There is a folder called commands. This is the older mechanism — single-file prompts invoked by slash command. A file at dot-claude slash commands slash deploy dot md creates the slash command slash-deploy the same way a skill folder does. The two mechanisms coexist; if a skill and a command share a name, the skill takes precedence. New workflows should be skills; existing commands continue to work.

There is a folder called agents. This is where you define custom subagents. Each subagent is a markdown file with frontmatter declaring its name, its description, the tools it can use, optionally its model and memory configuration. The body of the file becomes the subagent's system prompt. The subagent runs in its own context window. We will spend a whole lecture on subagents.

There is a folder called agent-memory. This is where subagents store their persistent memory if they are configured with a project-scoped memory field. Each subagent gets its own MEMORY dot md inside a subfolder named after the subagent. The first two hundred lines, or twenty-five kilobytes, load into the subagent's system prompt when it runs.

There is a folder called output-styles. This holds project-scoped output styles, which are markdown files that modify Claude's system prompt to change its response behaviour, tone, or format. Most output styles live at the user level; the project-scoped folder is for styles your team shares.

And outside the dot-claude folder, at the project root, there are three more relevant files. There is dot-m-c-p dot j-s-o-n — that is the dot-character, m-c-p, dot, j-s-o-n. This is where you declare the MCP servers that the project uses. It is committed to source control, so the whole team gets the same MCP setup. There is dot-worktreeinclude, which lists gitignored files that should be copied into new worktrees Claude creates — typically dot-env files, secrets, local configuration. And of course there is CLAUDE dot md itself, at the project root.

### Section Seventeen — The User dot-claude Folder

Inside your home directory, the dot-claude folder mirrors the project structure with a few additions.

There is settings dot j-s-o-n. This is your global default settings. Same schema as the project version. Project settings override these key-by-key. So if you set the model in your global settings to Sonnet, but the project settings set it to Opus, you get Opus in that project.

There is CLAUDE dot md. Your global personal preferences. Loaded alongside the project CLAUDE dot md in every session.

There is a folder called rules. Your user-level topic rules.

There is a folder called skills. Your personal skills, available in every project.

There is a folder called commands. Your personal commands.

There is a folder called agents. Your personal subagent definitions.

There is a folder called agent-memory. The home for subagents configured with memory field equal to user.

There is a folder called output-styles. Your personal output styles, including the built-in Explanatory and Learning modes.

There is a folder called themes. Custom color themes for the terminal interface. Each theme is a small JSON file defining a base preset and a set of color overrides.

There is keybindings dot j-s-o-n. Custom keyboard shortcuts for the interactive CLI. We will cover keybindings briefly in Lecture 3.

And then, importantly, there is a folder called projects. This is where Claude Code stores your auto memory, and it is also where session transcripts live. Let us look at that more closely, because it deserves its own discussion.

There is also a file in your home directory called dot-claude dot j-s-o-n — that is, the file whose name begins with a period, then the word claude, then a period, then j-s-o-n. This is *not* inside the dot-claude folder; it is alongside it. It holds your app state: theme, OAuth session, per-project trust decisions, your personal MCP servers, UI toggles. You rarely edit it directly; the slash-config command and trust prompts write to it.

### Section Eighteen — Application Data: Transcripts, Snapshots, History

Beyond the configuration you author, the home dot-claude folder holds data that Claude Code writes during sessions. This data deserves your attention because it is *plain text*, *not encrypted*, and it contains anything that passed through your sessions, including potentially sensitive file contents.

Inside dot-claude slash projects, organized by project, there are JSON-lines transcript files — one per session. Every message, every tool call, every tool result, written as it happens. If a tool read a dot-env file or a command printed a credential, that value is now in this transcript on disk. The documentation is unambiguous about this: anything that passes through a tool lands in a transcript on disk.

Inside the same projects folder, there is a memory subfolder per project — that is your auto memory, which we have already discussed.

Inside dot-claude slash file-history, there are pre-edit snapshots of files Claude has changed. This is what powers the checkpoint feature, the press-escape-twice rewind mechanism we discussed in Lecture 1.

Inside dot-claude slash plans, there are plan files written during plan mode.

Inside dot-claude slash debug, there are per-session debug logs, written only when you start with the dash-dash-debug flag or run slash-debug.

There is history dot j-s-o-n-l — every prompt you have ever typed, with timestamp and project path, used for up-arrow recall.

There are caches: paste-cache, image-cache, session-env, tasks, shell-snapshots, backups.

Most of these are subject to automatic cleanup. The setting cleanup-period-days controls how long transcripts, snapshots, plans, and per-session caches are retained. The default is thirty days. After that, they are deleted on startup.

A few paths are *not* automatically cleaned: history dot j-s-o-n-l persists indefinitely, as does the stats cache. If you want to clear all data for a particular project, there is a command — you can run claude space project space purge, optionally followed by a path. The command prints a deletion plan and asks for confirmation. It removes transcripts, auto memory, per-session task lists, debug logs, file history snapshots, matching prompt lines from history, and the project entry from dot-claude dot j-s-o-n. You can pass dash-dash-dry-run to preview the plan without deleting anything. You can pass dash-dash-all to purge state for every project at once.

There is one more knob worth knowing about. There is an environment variable called CLAUDE underscore CODE underscore SKIP underscore PROMPT underscore HISTORY which, if set, skips writing transcripts and prompt history entirely. This is the strongest data-minimization setting. In non-interactive mode there is also a dash-dash-no-session-persistence flag that does the same thing for a single invocation. If you are working with secrets and you want to be very strict about leaving no on-disk trail, those are the tools.

This is also the moment to mention something the documentation only barely emphasizes but that I want to make explicit. The disk layer is *plain text and unencrypted*. The only protection is your operating system's file permissions. If you have credentials, you should make sure your dot-claude folder is not in a place where a multi-user system or a cloud-backed folder synchronization service can expose it. Treat the dot-claude folder the way you treat your dot-s-s-h folder. Same kind of sensitivity.

### Section Nineteen — The Choose-The-Right-File Heuristic

The documentation provides a useful table — what I think of as the choose-the-right-file heuristic — for deciding which file to edit when you want to make a particular kind of change. Let me give it to you in the order that fits the framing of this lecture.

If you want to give Claude project context and conventions: edit CLAUDE dot md.

If you want to allow or block specific tool calls: edit settings dot j-s-o-n under the permissions key.

If you want to run a script before or after tool calls: edit settings dot j-s-o-n under the hooks key.

If you want to set environment variables for the session: edit settings dot j-s-o-n under the env key.

If you want to keep personal overrides out of git: edit settings dot local dot j-s-o-n.

If you want to add a prompt or capability you invoke with a slash command: create a skill at dot-claude slash skills slash some-name slash SKILL dot md.

If you want to define a specialized subagent with its own tools: create an agent file at dot-claude slash agents slash some-name dot md.

If you want to connect external tools over MCP: edit dot-m-c-p dot j-s-o-n at the project root.

If you want to change how Claude formats responses: create an output style at dot-claude slash output-styles slash some-name dot md.

Each of those is a different mechanism. Each lives in a different file. Each has a different scope and a different power. The advanced user keeps the map of mechanisms in their head, and the choice of file follows the choice of mechanism.

---

## Section Twenty — Synthesis: How The Three Layers Cooperate

Let us now pull back and see how the three layers cooperate, because this is where the full picture becomes coherent.

The disk layer is the *durable repository*. It holds, between sessions, every piece of authored state: your CLAUDE dot md, your rules, your skills, your agents, your settings, your MCP configuration. It also holds, between sessions, the auto memory Claude writes for itself. And it holds, in plain text, the transcripts of every session — which is how features like resume, fork, and rewind work.

When a session starts, the harness reads from the disk layer and constructs the initial state of the live layer. The system prompt loads. The MEMORY dot md index from auto memory loads. The CLAUDE dot md files from every level of the directory hierarchy concatenate and load. The unscoped rules load. The MCP servers connect, and their tool names load — with full schemas deferred unless you have set them to load eagerly. The skill descriptions load — except for skills marked disable-model-invocation, which stay completely silent. The status line configures. The output style installs.

Then the loop begins. You type a prompt. Claude calls tools. Each tool call adds content to the live layer. Path-scoped rules load when their trigger files are read. Hooks fire on tool events, sometimes adding to context through their additionalContext output, sometimes just doing their job silently. Skills load fully when invoked. As context fills, the live layer grows.

When the live layer approaches its limit, compaction runs. Older tool outputs are cleared first. Then older conversation is summarized. The summary replaces the verbatim history. But the harness re-reads the disk layer: CLAUDE dot md reloads, MEMORY dot md reloads, unscoped rules reload. Path-scoped rules and nested CLAUDE dot md files do not reload until their triggers fire again. Invoked skills are re-injected within a token budget. The session continues.

When the session ends, the live layer is gone — but the transcript has been written to disk, the auto memory has been updated by Claude, and the disk layer is updated and ready for next time.

Disk holds. Live flows. The two layers exchange material at session start, during the session through specific mechanisms, and at compaction. The authored layer — your CLAUDE dot md, your rules, your skills, your agents, your settings — sits on disk and crosses into live in well-defined ways. Once you can see this picture clearly, every decision about where to put a piece of information becomes principled.

---

## Section Twenty-One — Practical Patterns For The Python And Nuxt Developer

Let me make this concrete for the audience listening. You write Python services. You write Nuxt and SvelteKit frontends. Here are five patterns that should be in your repertoire from this point forward.

The first pattern is the FastAPI plus Nuxt monorepo CLAUDE dot md. At the project root, you write a CLAUDE dot md that captures the shared conventions: the package manager you use, the build and test commands for both halves, the directory layout. Inside the Python sub-package, you place a sub-CLAUDE dot md or a rules file that captures Python-specific rules: the type-checker you use, your linting configuration, the async conventions. Inside the Nuxt sub-package, you place a sub-CLAUDE dot md or rules file that captures frontend rules: the component naming, the state management library, the testing tools. The root file loads always; the sub-package files load on demand when Claude works in those directories. Total context cost at startup: tight. Coverage: complete.

The second pattern is the path-scoped testing rule. Create a file at dot-claude slash rules slash testing dot md with paths frontmatter matching double-star slash star dot test dot t-s and double-star slash star underscore test dot p-y. Inside it, write your testing conventions: descriptive test names, mock external dependencies, never internal modules, clean up side effects in teardown. The rule loads only when Claude reads a test file. The rule is silent in production code. Your context window thanks you.

The third pattern is the auto-memory-aware correction. When you correct Claude on a project-specific quirk — "this codebase uses the custom Result type, not exceptions"; "auth middleware expects the Bearer token in the Authorization header" — and Claude responds that it has learned the pattern, watch for the small "Writing memory" indicator. That correction is going into MEMORY dot md. Next session, Claude will start already knowing it. Over a few weeks, your project's MEMORY dot md becomes a startlingly rich record of the project's actual conventions, written by Claude, not by you. That is auto memory earning its keep.

The fourth pattern is the periodic slash-context audit. Once a week, in a real project session, run slash-context. Look at where your tokens are going. Is one MCP server consuming a quarter of your context? Switch it to tool search mode or disable it. Are skill descriptions eating more than you expected? Mark unused skills with disable-model-invocation. Are some CLAUDE dot md sections that have not been referenced in months still loading? Move them to rules with appropriate paths. Context, like dependency graphs, accumulates entropy. A periodic audit keeps it lean.

The fifth pattern is the pre-compact hook for long sessions. If you regularly run long sessions on architectural work, configure a PreCompact hook that archives the session transcript to a project-local folder before the summary fires. That way, even after compaction, you have a record of the verbatim reasoning. The hook is a few lines of bash. The peace of mind is large. We will cover the syntax in Lecture 8.

These five patterns are not the only ones. They are not even necessarily the most powerful. But they are the patterns I see again and again among advanced users — the patterns that show up unprompted in conversations between engineers who have actually internalized the three layers.

---

## Section Twenty-Two — A Note On Settings Versus Memory

I want to draw out one more distinction before closing, because it is a distinction that almost every user gets wrong at first, and it costs them.

Settings dot j-s-o-n and CLAUDE dot md serve *different purposes*. They are not interchangeable. They are not even similar.

CLAUDE dot md is context. It is text that Claude reads. Claude tries to follow it. There is no enforcement. If Claude decides, for whatever reason, not to follow an instruction, the harness does not stop it.

Settings dot j-s-o-n is configuration. It is interpreted by the harness, not by the model. Permissions in settings dot j-s-o-n actually block tool calls before they reach the model. Hooks in settings dot j-s-o-n actually run as code. Environment variables in settings dot j-s-o-n actually appear in the session's process environment. The model has no choice about any of it. If your settings deny a particular bash pattern, the bash pattern is denied. The model cannot decide otherwise.

This distinction matters when you are deciding where to put a behaviour. If the behaviour is "Claude should know that we use named exports, never default exports" — that is guidance, that is CLAUDE dot md. If the behaviour is "never let Claude run a bash command that includes the word rm" — that is enforcement, that is settings dot j-s-o-n under permissions deny. If the behaviour is "run the linter after every file edit" — that is automation, that is settings dot j-s-o-n under hooks. The same word — rule, convention, policy — covers all three, but the right home for each one is different.

The trap is using CLAUDE dot md for things that should be enforced, and then being surprised when the model occasionally ignores them. Vague writing about security in your CLAUDE dot md is not security. Code blocking unsafe operations in your settings *is* security. Pick the right layer for the right purpose, and your safety posture stops depending on the model's mood.

---

## Closing — The One Question To Take With You

Let me bring the three threads together one last time and then give you the question to take with you, the way we did at the end of Lecture 1.

Layer one, the authored layer: what you write. CLAUDE dot md at four scopes, rules with optional path scoping, the choice between always-loaded and lazy-loaded content. Specific, structured, short, consistent. Updated when you find yourself re-explaining something.

Layer two, the live layer: what flows through the model in a single session. Loaded at startup from the authored layer plus auto memory plus environment plus MCP plus skills. Grows with every tool call. Compacted when it approaches its limit, with a specific and knowable set of things that survive and do not survive that compaction. Inspectable through slash-context. Trimmable through subagents, lazy skills, and MCP tool search.

Layer three, the disk layer: where everything lives between sessions. The dot-claude folder at project scope, the dot-claude folder at user scope. Settings, hooks, rules, skills, agents, MCP configuration. Plain text transcripts, file-edit snapshots, auto memory, prompt history. Subject to a thirty-day cleanup by default. Treatable like your dot-s-s-h folder when it comes to sensitivity.

Three layers. They cooperate through well-defined mechanisms. You write the authored layer. The disk layer holds it. The live layer instantiates it and adds the conversation. Compaction circulates state from disk back into live when the live layer fills.

The question to take with you, the one you should ask before you ever type another prompt into a new project, is this.

*What does Claude need to know in every session, and where should it live so that it survives, scales, and stays cheap?*

Answer that question well and your work with Claude Code stops feeling fragile. The model stops forgetting things you said three days ago. The conventions stop slipping. Adherence rises. Compaction does not panic you. You can run hour-long sessions and have them stay coherent. You can move between projects and not have to re-explain who you are.

That is the promise of context engineering. It is the promise that, properly set up, your work with Claude becomes a relationship instead of a series of one-off transactions. The relationship is mediated by files. The files live on disk. They flow into context at the start of each session. They survive compaction in well-defined ways. They become richer over time as auto memory accumulates what you and Claude learn together.

In our next lecture, we are going to harden the boundary around all this work. Permissions. Permission modes. Sandboxing. The full safety surface of Claude Code. Because once you have a session that knows your project intimately, the next question is: how much do I let it do without asking?

We will pick up there.

---

*End of Lecture 2. Approximate spoken duration: sixty-five to seventy-five minutes. Anchored to the documentation files memory dot md, context-window dot md, and claude-directory dot md.*
