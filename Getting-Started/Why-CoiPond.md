# Why CoiPond

CoiPond turns coding agents into infrastructure: a fleet of sessions that start from events, run isolated and unattended, hand off to each other, and pull in a human only when one is actually needed.

Coding agents like Claude Code and Aider are powerful, but on their own they are one terminal, one task, one human watching. CoiPond makes them a fleet instead.

Concretely, it lets you:

- Run an agent **on a schedule** (nightly dependency bumps, a recurring triage pass).
- Run an agent **in response to a webhook** (a GitHub PR opened, an issue labeled, any JSON event).
- **Chain** agent runs into pipelines, with success/failure routing between steps.
- Keep every run **isolated** in its own container so a misbehaving agent cannot touch your host or another run's workspace.
- **Drop into a live terminal** for any session and drive the agent by hand when you want to.
- Get an **answer prompt** in the UI when an agent asks a question mid-run, instead of a stuck session nobody notices.

Everything runs on your own hardware, and there is no SaaS control plane. What an agent session can send beyond your machines depends on its network mode: the mode comes from the session's coi profile, or from the coi config when the profile and any profile it inherits from set none, and it is `restricted` unless one of them sets another. By default `restricted` blocks private networks and cloud metadata endpoints and allows the public internet, so the agent can send anything it can read to any public host; an `allowlist` profile limits a session to the hosts you list. Some `[network]` settings, in the profile or in the coi config, narrow or lift these limits - see [Network Profiles](../Configuration/Network-Profiles.md) and the coi [Network Isolation](https://github.com/coipond/coi/wiki/Network-Isolation) page.

## Use Cases

A few concrete things people build with CoiPond, and how they map to workflow nodes:

- **Nightly dependency updates.** A cron trigger fires an **ai** node ("update dependencies, run the test suite, open a PR if green"). Give its node a coi profile with an allowlist `[network]` (GitHub + your package registry + the model API), and mark the profile persistent and turn on **Keep runs on one machine** so the container stays warm. Route failure to a second node that files an issue.
- **PR review bot.** A GitHub webhook (`pull_request.opened`) hits a trigger node; an **ai** node reviews the diff and posts comments. Because the payload is available to the run, the prompt can reference the PR number and branch.
- **Issue triage.** A webhook on `issues.labeled` runs an **ai** node that reproduces, diagnoses, and either proposes a fix branch or asks a clarifying question - which surfaces in the UI as a **blocked** session for a human to answer.
- **Scheduled refactor / cleanup passes.** A cron **ai** node walks a codebase applying a standing instruction (dead-code removal, comment hygiene, test backfill), gated by an **approval** node before anything merges.
- **Multi-step pipelines.** Chain a **shell** node (build/setup) into an **ai** node (implement) into another **shell** node (run tests) into an **approval** gate, with failure edges routing to a cleanup or notification step.
- **Interactive pairing at scale.** Use **interactive** nodes to spin up ready-to-drive agent terminals on demand, each in its own isolated container, and jump into whichever one you need from the browser.

## Features

- **Trigger-based automation** - cron schedules, webhooks (generic JSON + per-trigger token URLs), workflow chaining, and manual triggers.
- **Multi-step workflows** - pipelines of node types (AI task, shell, interactive, approval, sleep, sub-workflow call) with success/failure routing between steps.
- **Visual workflow editor** - a React canvas for wiring nodes together; workflows are stored as portable [CNCF Serverless Workflow](https://open-workflow-specification.org/) v1.0 documents.
- **Parallel execution** - up to 10 executions per workflow at once, each in its own isolated containers; triggers over the limit queue until a run ends.
- **Autonomous *and* interactive sessions** - run an agent headless on a prompt, or drop into a live terminal and drive it yourself.
- **Isolated by default** - every session runs in its own Incus container via [coi](https://github.com/coipond/coi); what gets mounted and how the network is locked down is decided per session by a **coi profile** (the network mode falls back to the coi config when the profile and any profile it inherits from set none).
- **Human-in-the-loop** - approval gates and blocked-session handling when an agent asks a question mid-run.
- **Multi-machine ready** - scale from one box to a fleet of worker nodes sharing one database, with no change to how you author workflows.
- **Live terminals and visibility** - real-time xterm.js terminal streaming over SSE, admin status and per-node resource views, and centralized error tracking.

## CoiPond or coi

You can use coi on its own, or add CoiPond on top of it.

**coi** is a command-line tool that runs one coding agent in an isolated Incus container. It works without CoiPond, so for a single sandboxed agent run from the command line, coi is enough.

**CoiPond** is built on coi and runs every session through the `coi` CLI, so a CoiPond install needs coi too. Add it when one run becomes many: CoiPond starts sessions from triggers (a cron schedule, a webhook, another workflow, or a manual run), chains them into multi-step workflows with success/failure routing, gates steps behind approvals, gives you a web UI with live terminals, and scales from one machine to a fleet.

A schedule on its own does not need CoiPond. `coi run --prompt` runs the agent on a prompt to completion, so a cron job on your host can start it. See [Headless Orchestration](https://github.com/coipond/coi/wiki/Headless-Orchestration) for the conditions it needs.

For the mechanics behind all of this, see [How It Works](How-It-Works.md), and to set it up see [Getting Started](index.md).
