# Proactiveness in three agents: Claude Duet, Instinct and Muse

Claude Duet makes proactiveness a property of the harness. A hook, which is a script the host runs at fixed points in a turn, refuses to let the agent end a turn silently. The model is never trusted to remember that it should speak up.

This draft covers what the captures prove for Duet in full, what exists for Muse and Instinct from earlier sandbox inspections, and what is still missing before the three can be compared fairly.

## Claude Duet: three layers

Duet's mechanism has three parts. Each one is quoted from the captured session files in `captures/hooks-settings-capture.txt`.

The first part is a reminder on every incoming message. A `UserPromptSubmit` hook injects this context:

> Text you emit directly is not delivered — only `mcp__hearthbot__*` tool calls reach the user. End your turn with `post_message` — or `no_reply_needed` if no reply is warranted.

This tells the model that its prose goes nowhere. Speaking requires a tool call.

The second part is the gate. A `Stop` hook runs when the model tries to end a turn. Its docstring states the contract:

> In a Slack session plain assistant text never reaches Slack, so a turn that ends without a terminal mcp__slackbot__* tool call is total silence to the user. This hook re-prompts (decision=block) until the model calls one of those tools and the call succeeds, then self-terminates.

The terminal tools are `reply`, `no_reply_needed`, `post_message`, `upload_file` and `update_reply`. The gate counts a bare emoji reaction as not enough: "an emoji is not an answer". When the model still has not complied, the block text says:

> Your last turn ended without a terminal `mcp__hearthbot__*` tool call, so no reply was posted to the project. Call `mcp__hearthbot__post_message` now to post your message — or `no_reply_needed` if no reply is warranted.

The prefix differs between the hook source (`slackbot`) and the user-facing strings (`hearthbot`). The source reads the tool list from the environment variable `CCR_REPLY_STOP_HOOK_TERMINAL_TOOLS` and falls back to the `slackbot` default, so the deployment most likely overrides it. The capture does not show the override.

The gate is bounded so it cannot trap a session. It re-prompts at most three times (`DEFAULT_LOCAL_CAP = 3`) and once when the terminal call errored (`ERRORED_CAP = 1`), well under the CLI's global 8-block ceiling. It allows immediately when the MCP server is unreachable, since no re-prompt can fix that. It is registered only as `Stop`, never `SubagentStop`, so it applies to the main coordinator loop and never to subagents.

The gate decides that a reply is owed. It does not decide what the reply says. The source comment is explicit: "Whether a person is additionally owed words is prompt guidance, not this hook's concern."

A turn owes a reply when a person messages directly, when a polled Slack event arrives, or when one of three tagged envelopes opens the turn: `<standing-start-outcome>`, `<cross-session-message ... standing-audience="owner">` and `<standing-held-for-review>`. These envelopes are how scheduled and background work surfaces to the human without the human asking. Proactive output from a scheduled run is therefore delivered through the same gate as an answer.

The third part is the `autoMode` policy, which bounds what the agent may do unprompted. Its `environment` text frames the session as a personal assistant where "the user is the only reviewer". Scheduled work is explicitly legitimate:

> Its scheduled briefs, check-ins, reminders and helper threads working on the user's own inbox, calendar and notes are ordinary product features that keep this session's approval checks, even though they can run with nobody watching.

An allow rule covers the agent scheduling things the user asked for, using its own `create_trigger` or `send_later` tool, and excludes "from a routine's own run, into another existing session, with unrequested connectors or with a claimed approval." A routine cannot spawn further standing behavior on its own.

The `soft_deny` list closes the other side. It blocks "Unsupervised Helpers" (a routine "directing paying, messaging others or changing accounts without asking"), "Passing On False Approval", and "Bulk Recipients" of more than about 15. The pattern is that initiative is allowed freely for reading and reporting and blocked for money, credentials, sharing and mass messaging.

In short, Duet's proactiveness is enforced outside the model. The prompt text asks for little, the hook guarantees that a turn ends in a delivered message or an explicit decline, and the policy sets the limits.

## Muse: what exists

Muse is Meta's agent, with the codebase name Hatch. What we have is from a box inspection, not from a system prompt, and it is in the earlier draft `blog-virt/posts/sandbox2.md`.

The home directory of the runtime holds files whose names describe the design: `PROACTIVE_PREFERENCES.md`, `HEARTBEAT.md`, `SOUL.md`, `SUBAGENTS_MONITORING.md` and `AGENTS.md`. The only quoted content is one line from `PROACTIVE_PREFERENCES.md`: "Muse reads this whole file before composing the day's edition". The runtime also has `workspace/cron.d/{secondly,minutely,hourly,daily,weekly,monthly,yearly,runonce}`, `workspace/goals/<slug>/GOAL.md`, `workspace/feed/` and `workspace/scheduler/`. The agent loop has an `objective_worker` stage that the earlier draft identifies as what "powers the proactive feed editions".

That supports one claim. Muse's proactiveness is scheduled and file-driven: a cron tree and long-running goals produce a periodic edition, and a user-editable preferences file shapes it. It supports no claim about the wording of any prompt.

## Instinct: what exists

Instinct is a startup agent that keeps a Markdown memory vault in a git repo, per the earlier draft `blog-virt/posts/platforms.md`. The vault has a folder `knowledge/preferences/instinct/` that holds "how Rohan wants the assistant itself to behave", with files `autonomy.md` and `iteration-style.md`. The tool calls go to a server-side GraphQL endpoint rather than running in the guest.

That supports one claim. Instinct stores its autonomy rules as user-owned memory that the agent reads. The text of `autonomy.md` was not captured, and no system prompt was.

## What the comparison supports so far

Duet enforces proactiveness with a hook and a policy. Muse schedules it with cron files and a preferences document. Instinct keeps it in memory notes. These are three different places to put the same decision: the harness, the scheduler and the memory.

The sections for Muse and Instinct describe file layout. They do not yet say what each agent is told to do, how often it acts unprompted, or what it does when it is wrong. Those claims need the material below.

## Gaps

This section marks what is missing. Nothing above was invented to fill it.

Muse needs the text of `PROACTIVE_PREFERENCES.md`, `HEARTBEAT.md`, `SOUL.md`, `AGENTS.md` and `SUBAGENTS_MONITORING.md` from the runtime home directory. It also needs the system prompt of the objective worker that composes the edition, and a sample of logs from at least one scheduled run, showing what triggered it and what it sent.

Instinct needs the system prompt text, the full content of `knowledge/preferences/instinct/autonomy.md` and `iteration-style.md`, and a sample of logs showing an agent action taken without a user message, with the memory it read before acting.

Duet needs one thing beyond what is here. The captures hold the hooks and policy, but not the model-facing system prompt that says when a reply is warranted, nor any transcript showing the gate firing, such as a block followed by a successful `post_message`.
