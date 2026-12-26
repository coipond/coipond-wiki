# Core Concepts

These are the building blocks CoiPond composes: workflows and their nodes, the triggers that start them, and the executions and sessions that run them.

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
<tr><td><strong>Parallel runs</strong></td><td>How many executions of one workflow can run at once (1..10). More triggers queue.</td></tr>
<tr><td><strong>Concurrency key</strong></td><td>An optional per-workflow template, filled from the trigger payload. Executions with the same key run one at a time.</td></tr>
<tr><td><strong>coi profile</strong></td><td>The per-session TOML that tells <code>coi</code> how to build the container (image, mounts, network, git, tool config). Rendered fresh per session from the node's base profile plus session overlays.</td></tr>
<tr><td><strong>Network policy</strong></td><td>The egress rules for a session's container (open / restricted / allowlist / learn [coi v0.19.0 or newer]), applied by coi when the container launches. Not a separate object - a coi profile's <code>[network]</code> section sets them, and a profile that sets no <code>mode</code> takes it from the profile it inherits from or the coi config (see Network Profiles).</td></tr>
<tr><td><strong>Node (machine) / registry</strong></td><td>A worker machine in the fleet. Each self-reports health, image completeness, and its reachable URL into a shared registry via a heartbeat.</td></tr>
</tbody>
</table>

See also [Node Types](../Building-Workflows/Node-Types.md) for what each node does in depth, [Triggers](../Building-Workflows/Triggers.md) for how workflows start, [Workflows](../Building-Workflows/Workflows.md) for the routing mechanics, and [Network Profiles](../Configuration/Network-Profiles.md#modes) for the egress modes.

## Parallel Runs

Two workflow settings control how executions share the fleet:

- **Parallel runs** (`max_concurrent_executions`) - how many executions of the workflow run at once. The rest wait in the queue.
- **Concurrency key** - a template such as `{{issue_id}}`, filled from the trigger payload when an execution starts. An execution waits while an earlier unfinished one of the same workflow has the same key, and executions with other keys go ahead. Use it so two agents never work on the same item at once. Blank means no key.

CoiPond places each execution on any node with room, unless the workflow keeps its runs on one machine. Executions are not numbered, so to give an agent an identity or an item to work on, pass it in the trigger payload.
