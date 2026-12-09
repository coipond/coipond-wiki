# Core Concepts

These are the building blocks CoiPond composes: workflows and their nodes, the triggers that start them, and the executions, sessions, and slots that run them.

<table>
<thead>
<tr><th>Concept</th><th>What It Is</th></tr>
</thead>
<tbody>
<tr><td><strong>Workflow</strong></td><td>A named pipeline of nodes, stored as a CNCF Serverless Workflow v1.0 document. Owns settings (system prompt, timeouts, concurrency, persistence).</td></tr>
<tr><td><strong>Node</strong></td><td>One step in a workflow. Node types: <strong>ai</strong> (run an agent on a prompt), <strong>shell</strong> (run a script), <strong>interactive</strong> (a human-driven agent session), <strong>approval</strong> (a gate that waits for a click), <strong>sleep</strong> (a timed pause), <strong>trigger</strong> (an entry point: cron / webhook / manual), and <strong>workflow_call</strong> (invoke another workflow).</td></tr>
<tr><td><strong>Trigger</strong></td><td>What starts a workflow: a cron schedule, an inbound webhook (with a per-trigger token URL), the completion of another workflow, or a manual run.</td></tr>
<tr><td><strong>Execution</strong></td><td>One run of a workflow, pinned to the node that first placed it. Holds the workspace and walks the node graph.</td></tr>
<tr><td><strong>Session</strong></td><td>For an <strong>ai</strong>, <strong>shell</strong> or <strong>interactive</strong> node, one run inside a container - the unit that streams a terminal and produces a result. An <strong>approval</strong> node's session waits for a click instead, and a <strong>workflow_call</strong> node's session can wait for the runs of the workflow it invokes to finish. An execution produces one session per node visit, so a node visited twice (via a loop) produces two sessions.</td></tr>
<tr><td><strong>Slot (lane)</strong></td><td>A concurrency unit per workflow (1..10). Slots cap parallel executions; each lane is an isolated container.</td></tr>
<tr><td><strong>coi profile</strong></td><td>The per-session TOML that tells <code>coi</code> how to build the container (image, mounts, network, git, tool config). Rendered fresh per session from the node's base profile plus session overlays.</td></tr>
<tr><td><strong>Network policy</strong></td><td>The <code>[network]</code> section of a coi profile (open / restricted / allowlist / learn), applied by coi when the container launches. Not a separate object - it lives in the coi profile.</td></tr>
<tr><td><strong>Node (machine) / registry</strong></td><td>A worker machine in the fleet. Each self-reports health, image completeness, and its reachable URL into a shared registry via a heartbeat.</td></tr>
</tbody>
</table>

See also [Node Types](../Building-Workflows/Node-Types.md) for what each node does in depth, [Triggers](../Building-Workflows/Triggers.md) for how workflows start, and [Workflows](../Building-Workflows/Workflows.md) for the routing mechanics.

## Slot Prompt

When a workflow's `max_concurrent_executions` is above 1, each agent session gets the `session_slot` system prompt (name "Parallel Slot"). Its seeded text names no work tracker:

```text
PARALLEL EXECUTION: several agents run this workflow at once, each in its own
container, so coordinate on shared external work and never collide.

- You are agent $COIPOND_SLOT of $COIPOND_SLOT_COUNT (1-based). Use the slot
  number wherever you need a per-agent identity (a branch suffix, a lock name,
  a separate account or credential).
- Claim work by assigning the next ready, unclaimed item to yourself atomically,
  THEN start - so two agents can't grab the same one.
- Never touch an item claimed by another agent (it's being worked in another lane).
- Act under your own identity throughout so others can see who did what.
```

Seeding sets a prompt's text only when it creates the prompt and never overwrites an existing one, so the `session_slot` text on your install can differ from the text above. Check and edit it under <code>/system_prompts</code> to fit your tracker. For example, a customised prompt that gives each slot its own Redmine identity:

```text
PARALLEL EXECUTION: several agents run this workflow at once, each in its own
container and with its own identity in the work tracker (e.g. Redmine), so you
claim work by ownership and never collide.

- You are agent $COIPOND_SLOT of $COIPOND_SLOT_COUNT (1-based). Your tracker
  login is ai-<role>-$COIPOND_SLOT (e.g. ai-coder-$COIPOND_SLOT). Your container
  holds exactly one Redmine key named AI_<ROLE>_<SLOT>_REDMINE_API_KEY (e.g.
  AI_CODER_$COIPOND_SLOT_REDMINE_API_KEY) - self-discover it and assert whoami
  matches your login. Use only your own key.
- Claim work by assigning the next ready, unassigned item to yourself atomically,
  THEN start - so two agents can't grab the same one.
- Never touch an item assigned to another agent (it's being worked in another lane).
- Act as your own user throughout (status, comments, commits/branches) so the
  board shows who did what.
```
