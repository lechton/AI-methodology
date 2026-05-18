# Lecture 1 — The Agentic Loop And The Mental Model Of Claude Code

*Approximate spoken duration: sixty to seventy minutes.*

---

## Opening — A Question Most Engineers Get Wrong

Before we touch a single command, before we configure a single file, before we even open a terminal, I want you to sit with a question. It is the question that, in my experience, separates the people who use Claude Code as a clever autocomplete from the people who use it as an engineering partner. The question is this: *what is actually happening when you ask Claude to do something?*

Most engineers — even very capable ones, even engineers who have shipped production code with Claude for months — answer this question wrong. They answer it the way they would answer the same question about a chat interface, or about an inline code assistant in their editor. They imagine, more or less, that the model reads their prompt, thinks for a moment, and emits text. Sometimes that text happens to be code. Sometimes that code happens to be useful. The model, in this picture, is a kind of oracle: you pose a question, it returns a response, the interaction ends.

I am going to spend the next hour persuading you that this picture is not merely incomplete — it is actively misleading. It will cause you to write the wrong prompts. It will cause you to misdiagnose failures. It will cause you to be afraid of the things you should not be afraid of, and to be cavalier about the things you should be careful with. And worst of all, it will cause you to underuse the most powerful aspect of the tool you are paying for.

Because the real answer to that question — *what is actually happening when you ask Claude to do something?* — is not "the model produces text." The real answer is "the model enters a loop." A loop. Not a function call. Not a generation. A loop. And once you understand what kind of loop it is, what flows through it, what controls it, and what your role inside it is, every other concept in this entire lecture series is going to fall into place around that single idea.

So that is where we begin. The agentic loop. The mental model. Everything else is a refinement of these forty or fifty minutes.

---

## Section One — Why The Word "Agentic" Matters

Let us start with a piece of vocabulary that has been worn smooth by overuse. Agentic. You have heard it a thousand times in the last two years, mostly from people selling things. I want to give it back its sharp edges.

In the documentation for Claude Code, in the glossary file specifically, agentic coding is defined as a workflow where the AI can read files, run commands, and make changes autonomously while you watch, redirect, or step away — as opposed to chat-based assistants that only respond with text you must apply yourself. That is the definition. Read it slowly. Read it twice. Because the contrast it draws is the entire game.

A chat-based assistant proposes. You dispose. The model produces text; you, the human, take that text, evaluate it, paste it where it needs to go, run it, observe the result, and decide what to do next. The intelligence is on one side of the table; the action is on the other. They communicate through your hands and your eyes and the clipboard.

An agentic assistant does something fundamentally different. It does not just propose. It acts. It reads your files itself. It runs your commands itself. It observes the output itself. It decides what to do next itself. You are not the conduit between the model and the world anymore. The model has a direct connection — supervised, gated, but direct — to the world your code lives in. Your role shifts from translator to overseer. From hand to mind.

Now, why does this matter conceptually? Because the moment you give the model the ability to act, two things happen that did not happen before. First, the model can verify its own work. It can run the test suite, see the failures, read them, and revise. It does not need you to be the feedback channel. Second, and this is the deeper one, the model's behaviour becomes a *trajectory* rather than a single output. Instead of one shot — prompt in, response out — you get a chain of decisions that can branch, recover, course-correct, and converge on a result. That trajectory is the loop. And the loop is what makes this tool unrecognizable when compared to what we had three years ago.

So the word "agentic" is not marketing. It is a precise technical claim. It says: this thing acts. It says: the locus of action has moved from your hands to the model. It says: the relationship between you and the model is no longer query-response but rather supervisor-and-subordinate. Keep that frame. We will be returning to it constantly.

---

## Section Two — The Three Phases Of The Loop

Now, the loop itself. In the documentation file titled "how Claude Code works," the loop is described as having three phases. I want you to memorize them, because they are the skeleton of every interaction you will ever have with this tool. The three phases are: gather context, take action, and verify results.

Gather context. Take action. Verify results.

That is the loop. And then the loop repeats.

Let me draw it out for you. You give Claude a task — let us say, for the sake of an example, that you have a Python project, perhaps a FastAPI service, and you tell Claude: "the authentication is broken when the user's session token has expired; figure out what is happening and fix it."

In the first phase — gather context — Claude does not just stare at your sentence. It does not have your project memorized. So it goes and looks. It might search your codebase for files that match the word "auth." It might read those files. It might check the git log to see what changed recently. It might read the test file for authentication and see which tests are failing. None of this is generation in the chat sense. This is *investigation*. Claude is using tools to learn what it needs to know in order to act intelligently. And here is the crucial part: each piece of context it gathers feeds back into the next decision. If the first file it reads reveals that the project uses a particular session library, that fact changes which file it reads next. The investigation is not a fixed script. It adapts.

In the second phase — take action — Claude does the thing. It edits the file. It writes the patch. It modifies the test. The action is informed by everything that came before. And this is where you will notice, if you watch a session carefully, that Claude often takes several actions in a row, each one informed by the last. It might edit one file, realize that change requires a corresponding change in a second file, and edit that one too.

In the third phase — verify results — Claude checks its own work. It runs the test suite. It re-reads the file it just edited to confirm the change is correct. It checks for type errors. If the verification reveals a problem — say, a test is still failing, or a new test is now failing that was passing before — Claude does not stop. It loops. It goes back to phase one. It gathers more context now that it knows what went wrong. It takes another action. It verifies again. And it keeps doing this until either the verification succeeds, or it decides it cannot proceed and asks you, or it hits a limit you have set.

That is the loop. Gather, act, verify, repeat. Now here is the thing the documentation will tell you that I want you to really hear: *the three phases blend together*. They are not discrete. Claude does not announce, "I am now in phase one." It uses tools throughout the entire process, whether those tools are gathering, acting, or verifying. The phases are a conceptual decomposition for our benefit, so we can reason about what the agent is doing. In practice, the agent is just calling tools and observing results, over and over, until the task is done.

And let me say this clearly, because it bears repeating: the loop is *not* fixed. A simple question about your codebase might only need context gathering — Claude reads a file, summarizes it for you, done. A bug fix cycles through all three phases repeatedly. A refactor might involve extensive verification because there are many tests to run and many places where the change could have broken something. Claude decides what each step requires based on what it learned from the previous step. It chains dozens of actions together. It course-corrects along the way. The loop adapts to the shape of the work.

---

## Section Three — The Two Engines That Drive The Loop

Now, the loop is powered by two things. Two engines. If you understand these two engines, you understand the architecture of Claude Code at the deepest level. The documentation names them plainly: models and tools.

The model is what reasons. The tools are what act. Together, those two things constitute what the documentation calls the agentic harness.

Let me unpack that word for a moment, because it is one of the most useful concepts in this entire series. The agentic harness. In the glossary, it is defined as the tools, context management, and execution environment that turn a language model into a capable coding agent. Read that again. The model — the Claude model itself, whether that is Opus or Sonnet or Haiku — is not the agent. The model is the brain. The harness is the body. Claude Code is the harness; Claude is the model inside it. The harness supplies file access, shell execution, permission gating, memory loading, and the loop that chains actions together. Without the harness, the model can only produce text. With the harness, the model can do work.

This is a distinction with massive practical consequences. Because when you upgrade your model — when, say, you switch from Sonnet to Opus by typing the slash command slash-model — you are upgrading the brain. The body stays the same. Conversely, when you configure hooks, when you write a CLAUDE.md file, when you install a plugin — you are modifying the body. You are reshaping what the brain has access to and what it can do. The model is one variable. The harness is another. Both are tunable. Both matter.

So: model and tools. Let us look at each.

The model is Claude. Claude Code can run with different Claude models, and they have different tradeoffs. Sonnet handles most coding tasks well — it is fast, it is capable, it is the workhorse. Opus is the heavyweight: stronger reasoning, deeper analysis, better for complex architectural decisions or thorny debugging. Haiku is the lightweight: fast and cheap, useful when you are doing something simple and well-scoped, like listing files or extracting a single piece of information. You can switch models mid-session by typing the slash command slash-model, or you can start a session with a specific model by passing the dash-dash-model flag and the model name when you launch Claude. When the documentation says "Claude chooses" or "Claude decides," it is the model doing the reasoning. That is what reasoning means in this system.

The tools are what make the model agentic. Without tools, the model can only respond with text. That is a sentence I want you to actually hold in your head, because it is fundamental. *Without tools, the model can only respond with text.* The reason this tool can fix your bug instead of just suggesting how you might fix your bug is that someone wrote a set of tools — a file-reading tool, a file-editing tool, a shell-execution tool, a search tool — and wired them into the loop so that the model can call them and receive their results back. Each tool use returns information that feeds back into the loop, informing Claude's next decision.

---

## Section Four — The Five Categories Of Built-In Tools

The built-in tools generally fall into five categories. I will name them, and then we will discuss what each category represents about the kind of agency the model has.

The first category is file operations. This includes the tool called Read, which reads the contents of a file; the tool called Edit, which makes targeted modifications to existing files; the tool called Write, which creates new files or overwrites existing ones; and tools for renaming and reorganizing. File operations are how the agent manipulates your codebase directly. This is the surface that turns "suggesting a change" into "making a change."

The second category is search. This includes the tool called Glob, which finds files by pattern — you can ask for every TypeScript file under your source directory, every Vue component, every Python module in a particular package — and the tool called Grep, which searches the contents of files using regular expressions. Search is how the agent navigates a codebase it has never seen before. Without search, the agent would be blind in any project larger than a handful of files. With search, it can locate anything you can describe.

The third category is execution. This is the tool called Bash. The Bash tool runs shell commands. Anything you can type into a terminal — npm test, pytest, git status, docker compose up, a Python script you wrote, a build command, whatever — Claude can run through the Bash tool. This is the tool that lets the agent verify its own work, because verification almost always means running something and inspecting the output. It is also the tool with the largest blast radius, which is why permissions and sandboxing exist; we will come to those.

The fourth category is web. This includes the tool called WebSearch, which searches the public web, and the tool called WebFetch, which fetches the content of a specific URL and parses it. Web tools let the agent look up documentation, error messages, library references, anything that lives outside your project but might inform what it does inside your project.

The fifth category is code intelligence. This is the category that gives the agent the ability to see type errors, jump to definitions, find references. It is not always available out of the box; it requires the relevant code intelligence plugins for your language. But when it is available, it transforms the agent's experience of your code from "a text editor" to "an IDE." For someone working in TypeScript or Python with proper type information, this is significant.

Beyond those five categories, there are orchestration tools that let the agent spawn subagents, ask you questions, track tasks, and manage its own workflow. The tool called Agent spawns a subagent. The tool called Skill invokes a skill. The tool called AskUserQuestion lets the agent pause and ask you something it needs to know. The tool called TodoWrite lets the agent track its own progress through a multi-step task. We will get to all of those in later lectures.

The point I want you to take from this section is this: *the tool surface is the agent's surface of agency*. Whatever the tools can do, the agent can do. Whatever the tools cannot do, the agent cannot do — at least, not directly. So when you configure Claude Code, when you extend it, when you constrain it, what you are really doing is shaping the tool surface. You are deciding the boundary of what the agent is allowed to touch and how.

---

## Section Five — A Worked Example: Fixing The Failing Tests

Let me make all of this concrete with an example. This is paraphrased from the documentation, but I am going to slow it down and walk you through it in detail.

Suppose you say to Claude: "fix the failing tests in the authentication module." Let us trace what happens.

First, the model reads your prompt. It identifies the task. It decides that the first thing it needs to know is *which* tests are failing and *why*. So it makes its first tool call. It calls the Bash tool with a command like the one that runs your test suite — npm test, or pytest, or whatever the project uses. The tool executes. The output comes back. Maybe three tests are failing. The output includes the failure messages.

Now the model reads the output. It sees that the failures relate to session token validation. It decides it needs to look at the source code that handles session tokens. So it makes its second tool call. It calls the Glob tool to find files matching "auth" or "session." Or it calls the Grep tool to search for the function name that appeared in the failure message. The tool executes. A list of files comes back.

The model picks the most relevant file. It calls the Read tool. The file contents come back. The model reads through, identifies the suspicious code, perhaps notices that there is a missing null check or an off-by-one error in a timestamp comparison. It might call Read again on a second file, to see how that function is used elsewhere.

Now the model decides to take action. It calls the Edit tool with the specific change it wants to make. The tool executes. The file is modified. The model might also need to update a test file, so it calls Edit again on a different file. Two edits, two tool calls.

Now verification. The model calls Bash again, runs the test suite again. The output comes back. This time, all tests pass. The model considers the task done. It produces a final response — text only, no more tool calls — describing what it did. The loop ends.

That entire process, which might take Claude thirty seconds or two minutes, involved perhaps a dozen tool calls. Each tool call gave Claude new information. Each piece of information shaped the next decision. That is what we mean by agentic. And that is what we mean when we say the loop adapts. A simpler bug might have taken three tool calls. A nastier bug — one that turns out to involve a database migration or a configuration file — might have taken thirty. The shape of the loop is determined by the shape of the work.

---

## Section Six — Turns And Messages: A More Precise Anatomy

So far I have described the loop in fairly informal terms. Now I want to give you the more precise anatomy, the one you will see in the Agent SDK documentation, because once you understand this level of detail, you will be able to read logs, debug stuck sessions, and reason about cost in a way most users cannot.

The unit of the loop is called a turn. A turn is one round trip inside the loop: Claude produces output that includes tool calls, the harness executes those tools, and the results feed back to Claude automatically. This entire round trip happens without yielding control back to your code, if you are using the SDK programmatically. It just runs. Turns continue until Claude produces output with no tool calls. When that happens, the loop ends, and the final result is delivered.

Now, within each turn, several types of messages flow through the system. The SDK documentation names them precisely. Let me describe each one, because the names will come up again and again throughout this series.

There is a SystemMessage. This is a lifecycle event. The first message of any session is a SystemMessage with a subtype called "init." It contains the session metadata — the session identifier, the working directory, the model in use, and so on. Another SystemMessage type fires when the system performs a context compaction, which we will discuss in a moment.

There is an AssistantMessage. This is emitted every time Claude produces a response within a turn. It contains text content and tool call requests. Every time you see Claude write something in your terminal, that text is part of an AssistantMessage. Every time Claude calls a tool, that call is part of an AssistantMessage.

There is a UserMessage. This is slightly counterintuitive: it is emitted not only when you, the human, send a message, but also after each tool execution. The result of a tool call is wrapped in a UserMessage and sent back to Claude. So from Claude's perspective, the tool result looks like a user message arriving in the conversation. This is why the conversation history of an agentic session is so much richer than the conversation history of a chat session — it is full of tool calls and tool results interleaved with text.

There is a StreamEvent. This only appears when partial messages are enabled, and it contains raw streaming events from the API — text deltas as they arrive, tool input chunks as they form. Most users will not interact with StreamEvents directly, but if you are building a user interface on top of the SDK, this is how you get real-time updates.

And finally, there is a ResultMessage. This marks the end of the loop. It contains the final text result, the token usage, the cost in dollars, and the session identifier. The ResultMessage has a subtype field that tells you whether the run ended successfully or hit a limit. The subtype "success" means Claude finished the task normally. There are also error subtypes: "error_max_turns" means the session hit the maximum number of turns you allowed; "error_max_budget_usd" means it hit the dollar limit you set; "error_during_execution" means something went wrong, like an API failure or a cancelled request. The result field — the actual final text — is only present on the success subtype. So you should always check the subtype before reading the result.

Why am I telling you this in such detail? Because once you start running Claude Code in any kind of automated context — in a script, in a continuous integration pipeline, in a scheduled job — you will want to know exactly what came back, exactly why, and exactly how much it cost. The message types are the vocabulary of that observability. You cannot debug what you cannot name.

---

## Section Seven — Controlling The Loop: Turns, Budget, Effort, Permission

Now, by default, the loop runs until Claude finishes on its own. That is fine for well-scoped tasks. But what happens when you give Claude an open-ended prompt — "improve this codebase," "make this better" — and Claude just keeps going, calling tool after tool, racking up turns and tokens and dollars? You need controls. The harness gives you four.

The first control is maximum turns. There is an option, called max-turns in the Python SDK and maxTurns in the TypeScript SDK, that caps the number of tool-use turns. If you set it to thirty, the loop stops at thirty turns whether or not the task is done. When the limit is hit, the ResultMessage comes back with the subtype "error_max_turns," and you can choose whether to resume with a higher limit or accept the partial result.

The second control is maximum budget. There is an option, called max-budget-usd in Python and maxBudgetUsd in TypeScript, that caps the total cost of the session in US dollars. If the session crosses that threshold, it stops. The ResultMessage subtype is "error_max_budget_usd." This is the single most important control for production agents, because it bounds your worst case. Set a budget. Always set a budget.

The third control is effort level. This one is interesting because it does not control how many turns the loop takes; it controls how much reasoning Claude applies *within* each turn. There are five levels: low, medium, high, extra-high, and max. Lower effort means fewer tokens spent on thinking per turn, faster responses, cheaper sessions, and shallower analysis. Higher effort means deeper reasoning, more tokens, more cost, but better results on complex problems. For routine work — file lookups, simple edits — low effort is fine. For debugging, for refactors, for anything where the model needs to hold a lot of structure in its head, you want high or extra-high. On Opus 4.7, the documentation specifically recommends extra-high as the default for serious coding work.

The fourth control is permission mode. This determines what happens when Claude wants to use a tool that has not been pre-approved. The modes are: default, accept-edits, plan, do-not-ask, auto, and bypass-permissions. In default mode, Claude asks you before doing anything not on the allow list. In accept-edits mode, Claude can edit files and run common filesystem commands without asking, but still needs permission for arbitrary shell commands. In plan mode, Claude can only use read-only tools — it researches, it explores, it proposes a plan, but it does not touch your source. In do-not-ask mode, only pre-approved tools run; everything else is denied silently. In auto mode, which is a research preview, a separate classifier model approves or denies each call in the background, eliminating most of your prompts. In bypass-permissions mode, every allowed tool runs without asking — this is what you use inside a sandbox or a container where the agent cannot break anything important. You can cycle through these modes in an interactive session by pressing the Shift-Tab keyboard shortcut.

These four controls — max turns, max budget, effort level, permission mode — are the levers you have over the loop's behaviour. They are not fancy. They are not exotic. But they are the difference between an agent that runs reliably and one that surprises you.

---

## Section Eight — What Claude Can Access: The Surface Area In Your Project

Let us shift now from the mechanics of the loop to its inputs. When you launch Claude in a directory, what does it actually see? What is the surface area of its awareness?

When you run the command claude — which, just to be precise about it, you invoke by typing the five-letter word c-l-a-u-d-e at your terminal prompt while inside a project directory — Claude Code gains access to several things at once.

First, it gains access to your project. That means the files in your current directory and all of its subdirectories. It can also touch files elsewhere on your system, but only with your permission. The default scope is the project root and below.

Second, it gains access to your terminal. Any command you could run from the command line, Claude can run too: build tools, the git command, package managers like npm and pip and poetry and pnpm, system utilities, scripts you wrote yourself. If you can type it, Claude can type it. This is what makes the Bash tool so powerful and also why permissions matter.

Third, it gains access to your git state. The current branch, the uncommitted changes, the recent commit history. Claude can use this to understand what you have been working on, what is in flight, what was changed recently. This is enormously useful for tasks like "why did this start failing?" — because Claude can read the recent commits and find the change that broke things.

Fourth, it gains access to your CLAUDE.md file. This is a file at the root of your project — its name is the all-caps word CLAUDE followed by a period followed by the lowercase letters m and d, which is the conventional extension for a markdown file. We will spend an entire lecture on CLAUDE.md later in the series, because it is one of the most important configuration surfaces you have. For now, just know that CLAUDE.md is a place where you write project-specific instructions, conventions, and context that you want Claude to read every single time it starts a session in this project. "Use poetry, not pip." "All API responses must include a request identifier." "Run the linter before committing." Those kinds of rules live in CLAUDE.md.

Fifth, it gains access to auto memory. This is a different file, with the all-caps name MEMORY followed by a period followed by m-d, and it lives in a per-project location inside what is called the Claude directory — that is, a folder whose name begins with a period followed by the word claude, which sits inside your home directory. Auto memory is the Claude-written counterpart to CLAUDE.md. CLAUDE.md is what you write for Claude. Auto memory is what Claude writes for itself, based on your corrections and preferences. The first two hundred lines or twenty-five kilobytes of MEMORY.md, whichever comes first, load at the start of every session.

Sixth, it gains access to whatever extensions you have configured. MCP servers for external services. Skills for reusable workflows. Subagents for delegated work. Plugins that bundle all of those together. We will spend multiple lectures on each of these.

Now, the punchline of this section is the one the documentation states plainly and that I want you to absorb: *because Claude sees your whole project, it can work across it*. When you ask Claude to fix the authentication bug, it searches for relevant files, reads multiple files to understand the context, makes coordinated edits across them, runs tests to verify the fix, and commits the changes if you ask. This is fundamentally different from inline code assistants that only see the current file. The unit of work for Claude Code is not the file. It is the project.

---

## Section Nine — Sessions: Independent, Resumable, Forkable

Now let us talk about sessions, because the session is the second-most important concept in this lecture, after the loop itself.

A session is one conversation tied to a directory. It has its own independent context window. When you launch Claude in a project, you start a session. Every message you send, every tool call Claude makes, every result that comes back — all of it is written, as it happens, into a plaintext file in what is called the JSON-lines format, which is stored in a per-project folder inside the dot-claude directory in your home folder. That file is the session's transcript. It is the ground truth of what happened.

There are three things you can do with a session that I want you to know about.

You can resume a session. If you start working on something, then close your terminal, then come back tomorrow morning, you do not have to start over. You can run the command claude with the flag dash-c, or with the longer flag dash-dash-continue, and Claude will reopen the most recent session in your current directory and pick up exactly where you left off. The full context — what was discussed, what files were read, what changes were made — is restored. New messages append to the existing conversation.

You can also resume by using the slash command slash-resume from inside an active session. This brings up a picker that shows you sessions you can return to, with keyboard shortcuts to widen the list to other worktrees or projects on your machine.

You can fork a session. Forking is subtly different from resuming. When you fork, you copy the conversation history into a brand new session with a new identifier, leaving the original untouched. You do this with the flag dash-dash-fork-session, or with the slash command slash-branch. Why would you fork? Because sometimes you want to try a different approach without disturbing the original line of work. You can fork, take the conversation in a new direction, and if it does not pan out, you still have the original session intact. Forking is a kind of version control for conversations.

And third, you can run parallel sessions. Each session is tied to a directory, so if you create separate directories — typically by using git worktrees, which are git's mechanism for having multiple branches checked out into multiple directories simultaneously — you can run multiple Claude sessions in parallel, each one working on a different branch, without them stepping on each other. The documentation describes a flag called dash-w which can launch Claude with an automatic worktree isolation, putting Claude in a separate worktree under the dot-claude folder so changes stay on a separate branch.

But here is the punchline of sessions, the line from the documentation I want you to memorize: *sessions are independent*. Each new session starts with a fresh context window. It does not inherit anything from previous sessions. This is by design. If you want information to persist across sessions, you have to write it to one of the persistent surfaces — CLAUDE.md, or auto memory, or a skill, or a plugin. Sessions are ephemeral. Persistence is opt-in.

---

## Section Ten — The Context Window: What Fills It, What Compaction Is, What Survives

Now we arrive at the most operationally consequential concept of this entire lecture: the context window.

The context window is the working memory of a session. It is, at any moment, the total amount of information available to Claude. Every system instruction, every line of your CLAUDE.md, every loaded skill description, every tool definition, every message you have sent, every message Claude has produced, every tool call and its result — all of it lives in the context window. And the context window has a finite size. There is only so much that can fit.

As you work, the context window fills up. A long conversation, with many tool calls and many file reads, accumulates a lot of content. Reading a large file might consume several thousand tokens in a single turn. Running a verbose command might consume several thousand more. After a few dozen turns of complex work, the context window can be quite full.

At some point, if you do nothing, the context window will reach its limit. And at that point, something has to give. The harness handles this through a mechanism called automatic compaction, which I want to explain carefully because misunderstanding it is one of the most common sources of frustration with this tool.

When the context window approaches its limit, the harness first tries to free space by clearing older tool outputs. The thinking here is that the *results* of a tool call from twenty turns ago are usually less important than the *decisions* that were made based on them. So those bulky results get cleared first.

If clearing tool outputs is not enough, the harness then summarizes older parts of the conversation. It replaces a long stretch of messages with a much shorter summary of what happened. This is the compaction step. Your most recent exchanges and key code snippets are preserved; older detailed instructions may be lost in the summary.

This is the most important sentence in this entire section, so listen carefully: *specific instructions you gave Claude early in the conversation may be lost during compaction*. If you spent the first ten minutes of a session explaining your project's conventions in chat, and then compaction happens an hour later, those explanations may be summarized away. Claude no longer has them verbatim. It has a summary.

This is why you put persistent rules in CLAUDE.md and not in conversation history. CLAUDE.md survives compaction. It is re-injected on every request. It is the *durable* layer. Anything you tell Claude only in chat is part of the *volatile* layer, and the volatile layer can be summarized at any moment.

You have several controls over compaction. First, you can add a "Compact Instructions" section to your CLAUDE.md file telling the compactor what to preserve. The compactor reads CLAUDE.md just like any other context, so you can include guidance about what matters: preserve file paths that have been touched, preserve test results, preserve decisions and the reasoning behind them. Second, you can trigger compaction manually with the slash command slash-compact, optionally with a focus, like slash-compact followed by the phrase "focus on the API changes," which tells the compactor what to keep relative to what to drop. Third, there is a hook called PreCompact that can run custom logic before compaction occurs, for example to archive the full transcript somewhere safe before it gets summarized away.

You can also inspect what is currently in the context window. Run the slash command slash-context and you will see a breakdown of what is consuming space. This is enormously useful when a session feels sluggish — you can see whether it is the conversation, or a particular MCP server, or a giant tool output, that is eating your budget.

Now, there is a failure mode worth knowing about. If a single file or tool output is so large that the context window refills immediately after each summary — for example, if you tried to read a one hundred thousand line log file — the harness eventually stops auto-compacting and shows an error instead of looping forever. The documentation calls this the "thrashing error." If you hit it, you need to break up whatever you were trying to load, or use a subagent to handle the large input in isolation.

Two other features help you keep context efficient. Skills load on demand: Claude sees only a short description of each available skill at session start, and the full content of the skill only loads when the skill is actually used. So having a dozen skills available costs you only a dozen short descriptions, not a dozen full skill bodies. Similarly, MCP tool definitions are deferred by default and loaded on demand through a mechanism called MCP tool search. Only tool names consume context at startup; full schemas load when the model decides to use a specific tool. You can run the slash command slash-mcp to see the per-server cost of each MCP connection.

Subagents are the heaviest tool in your context-management toolkit. When you spawn a subagent, it runs in its own fresh context window, completely separate from your main conversation. The subagent's tool calls and results do not bloat your main context. When the subagent finishes, it returns a summary, and only that summary lands back in your main conversation. So a subagent that reads thirty files and produces a five-sentence summary costs your main conversation only five sentences. This isolation is why subagents are essential for long sessions.

Hold this idea in your head: *context is a budget*. Every feature you add to a session — every skill, every MCP server, every long conversation — spends some of that budget. Managing context is the single most underrated skill of an advanced Claude Code user.

---

## Section Eleven — Two Safety Mechanisms: Checkpoints And Permissions

Now I want to talk about safety. Because once you understand that this tool can write to your files and run arbitrary commands on your machine, the next reasonable question is: how do I keep it from breaking things? The harness gives you two layers of protection. They are called checkpoints and permissions.

Let us take checkpoints first. Every file edit Claude makes is reversible. Before Claude modifies any file, the harness takes a snapshot of that file's current contents and stores the snapshot locally. If you do not like the change, you can rewind. You can press the Escape key twice in your terminal session to rewind to a previous state, or you can run the slash command slash-rewind, or you can simply tell Claude in plain English to undo what it just did.

Checkpoints are local to the session. They are separate from git. They cover file changes that Claude makes through its file-operation tools — Read, Write, Edit. They do not cover actions that affect remote systems. If Claude has run a database migration, or deployed code, or called an external API that changed something, you cannot rewind that. The checkpoint system is for *local* file changes only. That is part of why Claude asks before running commands with external side effects: because those commands are not checkpointable.

Now, permissions. Permissions are the broader layer. They control what Claude can do without asking you first. There are two parts to the permission system: permission modes and permission rules.

Permission modes are the baseline. We discussed them earlier when we talked about controlling the loop. You cycle through them in the CLI by pressing the Shift-Tab keyboard shortcut. The default mode asks you before any file edit or shell command. The accept-edits mode auto-approves edits and common filesystem commands while still asking for other shell operations. The plan mode restricts Claude to read-only tools and produces a plan you approve before any change. Auto mode delegates the approval decision to a separate classifier model. Bypass-permissions runs everything without asking — that is for sandboxed environments where the agent cannot break anything.

Permission rules are the fine-grained layer that sits on top of the mode. You can write rules in your settings file that say "always allow npm test," or "always allow git status," or "never allow rm" — that is, the dangerous delete command. Rules are evaluated in a specific order: deny first, then ask, then allow. The first matching rule wins.

The settings file where you put these rules is named settings dot j-s-o-n, and it lives inside the dot-claude folder. There are several layers of settings — managed by your organization, set by command-line argument, defined per-project, defined globally for your user — and they merge according to a precedence order. We will spend an entire lecture on permissions and another on settings, so I will not go deep here. The point for now is: the harness gives you a way to express, in durable configuration, exactly what Claude is allowed to do without bothering you. The defaults are conservative. As you build trust with the tool, you loosen them. That is the normal progression.

There is also a third layer worth mentioning, called sandboxing, which provides OS-level filesystem and network isolation for the Bash tool. With sandboxing enabled, you define a boundary upfront — these directories are writable, these network destinations are reachable — and Claude can work freely within that boundary without per-command approval prompts. Sandboxing is the protection of last resort: even if your permission rules let something through, the sandbox can still stop a command from touching files outside its allowed scope. We will cover sandboxing in detail in the lecture on permissions and safety.

---

## Section Twelve — Your Role In The Loop: Interrupt, Steer, Iterate

I want to bring you, the human, back into the picture, because it is easy to listen to a description of an autonomous agentic loop and forget that you are part of it.

You are part of the loop. You can interrupt at any point. If Claude is going in a direction you do not like, you do not have to wait for it to finish. You do not have to start over. You just type your correction and press Enter. Claude will stop what it is doing and adjust its approach based on your input. This is one of the most important workflow patterns to internalize, because the alternative — letting a bad direction continue to completion, then trying to fix it — wastes turns and tokens and your own time.

So: watch the loop. When you see Claude reading a file you know is irrelevant, interrupt. When you see Claude about to take an action you do not want, interrupt. When you have new information that should change the approach, interrupt.

The documentation describes this beautifully. It says: it is a conversation. You do not need perfect prompts. Start with what you want, then refine. If the first attempt is not right, you do not start over. You iterate. You correct. You steer.

Now, there are a few principles for working effectively with Claude that are worth pulling out explicitly, because they will save you hours.

The first principle is: be specific upfront. The more precise your initial prompt, the fewer corrections you will need. Reference specific files. Mention constraints. Point to example patterns. A vague prompt like "fix the checkout flow" will work, but you will spend time steering. A specific prompt — "the checkout flow is broken for users with expired cards; check the payments source directory for the issue, especially the token refresh logic, and write a failing test before fixing it" — will often succeed on the first attempt.

The second principle is: give Claude something to verify against. The agent performs better when it can check its own work. Include test cases. Paste a screenshot of the expected user interface. Define the output you want. If you say "implement a function called validate-email" and you also say "test cases: the input 'user at example dot com' should return true, the input 'invalid' should return false, the input 'user at dot com' should return false, run the tests after," then Claude has a target to hit and a way to know whether it hit it. The presence of an automated check transforms agentic work, because the loop now has a clear verification phase.

The third principle is: explore before implementing. For complex problems, separate research from coding. Use plan mode — the keyboard shortcut is Shift-Tab pressed twice — to put Claude in read-only mode. Then ask Claude to analyze the codebase first, read the relevant directories, and produce a plan. Review the plan. Refine it through conversation. Then exit plan mode and let Claude implement. This two-phase approach almost always produces better results than jumping straight to code, especially on architectural tasks.

The fourth principle is: delegate, do not dictate. Think of working with Claude the way you would think of delegating to a capable colleague. Give context and direction, then trust Claude to figure out the details. You do not need to specify which files to read or which commands to run. You give the goal, you give the constraints, you give the verification criterion, and Claude figures the rest out. Over-specifying the steps is actually counterproductive, because it prevents Claude from adapting when it discovers something you did not know.

And there is one more thing the documentation mentions that I find delightful and that I want to share, because it is an underused superpower. Claude Code can teach you how to use Claude Code. You can ask questions like "how do I set up hooks?" or "what is the best way to structure my CLAUDE.md file?" and Claude will explain. It has been trained on its own documentation. It also has a few built-in commands to help you get started: the slash command slash-init walks you through creating a CLAUDE.md for your project; the slash command slash-agents helps you configure custom subagents; the slash command slash-doctor diagnoses common issues with your installation. Treat the tool as a tutor in addition to a worker.

---

## Section Thirteen — The Extension Layer: A Preview Of Where We Are Going

We are coming toward the end of this lecture, but I want to spend a few minutes giving you the map of where the rest of this series is going to take you, because the entire architecture of Claude Code makes sense once you see the layers.

Underneath everything is the model — Claude, in one of its variants — the reasoning engine.

Around the model is the harness — Claude Code itself — which provides the tools, the loop, the permission gating, the context management, the sessions, the checkpoints. We have just spent an hour on the harness.

On top of the harness sits an extension layer. The extension layer is how you customize what Claude knows, how Claude behaves, what Claude can do, and how Claude responds to events. There are five main extension primitives, and each one of them gets its own lecture in this series.

The first extension primitive is CLAUDE.md and the broader memory system — the persistent context that loads every session. This is the cheapest extension, the one you should reach for first. It is just markdown. It is just text. But it is in every session, every time, and it shapes everything.

The second extension primitive is skills. A skill is a markdown file containing knowledge, workflows, or instructions, packaged in a particular way. Skills can be invoked manually by typing a slash command, or they can load automatically when Claude decides they are relevant. Skills are the most flexible extension you can write. We will spend a whole lecture on them.

The third extension primitive is MCP — the Model Context Protocol. MCP is the open standard for connecting Claude to external services. It is how Claude talks to your Postgres database, to Slack, to Jira, to a browser. It is how you give Claude new tools that the harness did not ship with. MCP is the highest-leverage extension you can configure.

The fourth extension primitive is subagents. A subagent is a delegated worker that runs in its own isolated context window and reports a summary back to the main conversation. Subagents are how you keep your main context lean while still doing large amounts of work. They are also how you parallelize.

The fifth extension primitive is hooks. A hook is a deterministic handler that fires at a specific lifecycle event — before a tool runs, after a file edit, when a session starts, when the agent finishes. Hooks are how you add automation that must run on every matching event, regardless of what the model decides. Hooks turn a non-deterministic agent into a system with deterministic guarantees at its edges.

And on top of all of those is the packaging layer: plugins and marketplaces. A plugin bundles skills, hooks, subagents, and MCP servers into a single installable unit. A marketplace distributes plugins to your team or to the public.

Underneath the model and above the user there is also a related concept worth previewing: agent teams. Where a subagent runs inside a session and reports only to its parent, an agent team is a collection of independent Claude Code sessions coordinated by a team lead, with shared task lists and peer-to-peer messaging. Agent teams are experimental. We will get to them in the lecture on subagents and teams.

I want you to hold this map in your head. Model, harness, extensions, packaging. As we go through the rest of the series, each lecture is a deep dive into one layer. By the end, you will be able to look at any problem and decide, in seconds, where the right intervention belongs. "Is this something Claude needs to know every session? Then it goes in CLAUDE.md. Is it a workflow I want to invoke on demand? That is a skill. Is it a thing Claude needs to do automatically every time a file is saved? That is a hook. Is it an external system it needs to reach? That is an MCP server. Is it a long, isolated research task? That is a subagent. Is it a package I want to share with my team? That is a plugin." Different problems, different layers. Once you can locate a problem on this map, the solution is almost always within reach.

---

## Section Fourteen — A Sketch For The Python And SvelteKit Developer

Let me make this concrete for the audience listening to this. You know Python. You have built FastAPI services, or Django applications, or data pipelines with pandas and PyTorch. You also know the Nuxt and SvelteKit world — you have built server-side-rendered frontends, you have set up routes, you have written components and stores. You have lived inside the Node ecosystem and the Python ecosystem at the same time.

Where does the agentic loop change your work?

Consider a typical task in a Python service. You need to add a new endpoint, with validation, with a database migration, with tests. In the chat-assistant model of the world, you would describe the change, paste in the existing code, get back a code suggestion, paste it into your file, run the migration manually, write the tests yourself, run them, find a failure, paste it back, get a fix suggestion, and so on. The intelligence is fragmented across many short interactions, each one mediated by your hands.

In the agentic model, you describe the task — "add an endpoint for retrieving a user's billing history, paginate by twenty results, include the cursor in the response, follow the patterns in the existing endpoints under the routers folder, add a migration if a new table is needed, and write tests for both the empty and the populated cases." Claude reads the existing endpoints to learn your patterns. It reads your models to understand your schema. It creates the migration. It writes the route. It writes the tests. It runs them. It hits a failure, reads the error, fixes the code, runs the tests again. It tells you, "done; here is the summary." Your hands have not moved.

Now consider a SvelteKit task. You need to add a new server-side route, with a load function, with a corresponding page component, with proper TypeScript types, with a unit test for the load function and an end-to-end test that exercises the rendered page. Same pattern. Claude reads your existing routes, picks up your conventions, scaffolds the new route, writes the load function, writes the page, writes the tests, runs the type checker, fixes the inferred type errors, runs the tests, reports back. You can spot-check, redirect, or accept.

The work you used to do — the literal typing, the file shuffling, the test-running — collapses. What you are left with is what should always have been your job in the first place: deciding what to build, deciding when it is correct, and deciding what is good enough. The agentic loop does not replace the engineer. It replaces the mechanical residue around the engineer's actual work.

This is also where the failure modes show up, by the way. The thing that goes wrong is almost never that Claude cannot write the code. Modern Claude models can write almost any code you can describe. The thing that goes wrong is that Claude builds the wrong thing — because you did not specify enough, because there is a convention that lives only in your head, because the verification criterion was fuzzy. That is why the principles we discussed earlier are so important. Be specific. Give Claude something to verify against. Use CLAUDE.md to encode the conventions Claude cannot infer. Use plan mode for anything architectural.

---

## Section Fifteen — A Few Subtleties Worth Knowing Now

Before we close, I want to plant a few seeds that will sprout in later lectures, because if you can hold these subtleties in mind from the start, you will understand the rest of the series more deeply.

The first subtlety is about parallel tool execution. When Claude requests multiple tool calls in a single turn, the harness can run them concurrently or sequentially depending on the tool. Read-only tools — Read, Glob, Grep — can run concurrently because they do not interfere with each other. Tools that modify state — Edit, Write, Bash — run sequentially to avoid conflicts. This is invisible to you most of the time, but it is one reason why the agent feels fast: when it wants to read five files at once, it reads five files at once. Custom tools default to sequential execution; if you write your own tool and you know it is safe to run in parallel, you can mark it as read-only and the harness will treat it accordingly.

The second subtlety is about hooks. We will spend a whole lecture on hooks, but I want you to know now that hooks run in *your* application process, outside the agent's context window. They do not consume context. They are also able to short-circuit the loop: a pre-tool-use hook that rejects a tool call prevents that call from executing, and Claude receives the rejection as if the tool had refused. This makes hooks the perfect place to put policy that you do not want the model to be able to talk its way around. A hook that blocks any Bash command containing the word "rm" cannot be bypassed by a clever prompt. It is enforced by code, not by persuasion.

The third subtlety is about non-interactive mode and bare mode. There is a flag, dash-p or dash-dash-print, which puts Claude into non-interactive mode. It executes a single prompt and exits, without entering a conversation. This is what you use in scripts, in continuous integration pipelines, in any context where you want a one-shot run. There is also a separate flag, dash-dash-bare, which skips the auto-discovery of hooks, skills, plugins, MCP servers, auto memory, and CLAUDE.md. Bare mode runs only with what you pass on the command line. It is recommended for continuous integration and scripted calls where you need identical behaviour across machines regardless of local configuration. Both flags become important once you start automating; we will return to them.

The fourth subtlety is about session storage. Every session you run is stored as a JSON-lines transcript in a per-project folder inside the dot-claude directory in your home. Those transcripts are plain text. You can read them. You can grep them. You can write tools that process them. This is hugely useful for analyzing what you and Claude actually do together — what kinds of tasks come up, which patterns succeed, which fail. We will not dwell on this in this lecture, but I want you to know that the data is there.

The fifth subtlety is about surfaces. The agentic loop, the tools, the capabilities I have described — they are the same everywhere you use Claude Code. The terminal. VS Code. JetBrains IDEs. The desktop app. The web interface at claude dot ai slash code. Slack, through the Slack integration. The browser, through the Chrome extension. The interface changes; the engine does not. Your CLAUDE.md and your settings and your skills work the same way across all of them. Pick the surface that fits the moment — the terminal for raw speed, VS Code for inline diffs, the web for working away from your laptop — but understand that you are talking to the same agent.

---

## Closing — The One Question To Take With You

Let me bring you back to where we started. I asked you, at the very beginning, what is actually happening when you ask Claude to do something. We have spent an hour on that question. Let me summarize the answer in a single, condensed form, and then ask you a final question of your own.

What is happening is this. Claude — the model — is sitting inside a harness — Claude Code — which gives it tools. When you send a prompt, the model enters a loop. In each iteration of the loop, the model evaluates the current state, decides on an action, calls a tool to perform that action, observes the result, and decides what to do next. The loop continues, turn after turn, until the model produces a response with no tool calls. At that point the loop ends and you receive a final result. Around this loop sits a context window, which holds everything the model has seen so far. As the context fills, older portions are summarized through compaction; the durable layer of CLAUDE.md and auto memory survives. Around the context sit safety mechanisms: checkpoints, which let you rewind file changes; permissions, which gate what the agent can do without asking; sandboxing, which physically isolates the Bash tool. Around all of that sit your controls: max turns, max budget, effort level, permission mode. And around those sit the extensions — CLAUDE.md, skills, MCP, subagents, hooks, plugins — which let you reshape the harness for your project, your team, your work.

That is the picture. That is the mental model. Hold it.

Now, the final question. The one to take with you. The one you should ask yourself every time you sit down to use this tool.

*What in the loop am I trying to change?*

When something goes wrong, the question is not "is Claude bad at this?" The question is which part of the loop needs to change. Is it the model — should I switch to Opus for this task? Is it the context — is something important missing from CLAUDE.md? Is it the tools — does Claude need an MCP server it does not have? Is it the verification — am I not giving Claude a way to check its own work? Is it the permission — is Claude being blocked from doing what I need it to do? Is it the budget — did the session hit a turn limit before finishing? Is it me — am I being too vague, am I dictating instead of delegating, am I failing to interrupt when I should?

Every advanced technique we are going to learn in this series is, in one way or another, a way of answering that question. CLAUDE.md is a way of changing what enters the loop. Skills are a way of changing what Claude can invoke inside the loop. MCP is a way of changing the tool surface of the loop. Subagents are a way of running auxiliary loops without polluting the main one. Hooks are a way of inserting deterministic behaviour at specific phases of the loop. Plugins are a way of distributing all of those changes to other people.

So when you walk away from this lecture, walk away with the loop. Walk away with the picture of an agent, in a harness, repeatedly evaluating, acting, observing, deciding — until it is done or until you stop it. Walk away knowing that every concept in the next nine lectures is just an answer to the question of how to shape that loop more precisely.

In our next lecture, we are going to take the deepest dive into the single most important durable surface in the entire system: the context engineering layer. CLAUDE.md, the context window itself, and the dot-claude directory where all of this state lives on your disk. Those three things are what make a session of Claude Code feel like it understands your project — or, when they are wrong, what make it feel like it is constantly forgetting what you told it. We will fix that.

For now, though, sit with the loop. Watch Claude in your terminal next time you use it. Notice the tool calls. Notice the gathering, the acting, the verifying. Notice where the loop adapts. Notice where you would intervene. You will find that, even before you have learned any of the advanced techniques, just *seeing* the loop transforms how you work with it.

We will pick up there.

---

*End of Lecture 1. Approximate spoken duration: sixty to seventy minutes. Anchored to the documentation files how-claude-code-works dot md, agent-sdk underscore underscore agent-loop dot md, and glossary dot md.*
