# Configuration

CoiPond is configured through environment variables, a scoped env-var store that controls which secrets reach session containers, a queue split that keeps container-free machines from picking up container work, and database connection timeouts. This page covers all four, plus the node agent's worker watchdog.

## Environment Variables

Copy `.env.example` and edit. The essentials:

<table>
<thead>
<tr>
<th>Variable</th>
<th>Required</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>DATABASE_URL</code></td>
<td>yes</td>
<td>PostgreSQL connection string (shared by every machine in a fleet).</td>
</tr>
<tr>
<td><code>RAILS_MASTER_KEY</code></td>
<td>yes</td>
<td>Rails credentials key (from <code>config/master.key</code>), or set explicitly.</td>
</tr>
<tr>
<td><code>ANTHROPIC_API_KEY</code></td>
<td>for Claude</td>
<td>API key used by Claude-based agents and sub-agent delegation.</td>
</tr>
<tr>
<td><code>GH_TOKEN</code></td>
<td>optional</td>
<td>GitHub token for git/PR sessions. Falls back to <code>gh auth token</code>.</td>
</tr>
<tr>
<td><code>SSH_PRIVATE_KEY</code></td>
<td>optional</td>
<td>SSH key content for git/SSH-based sessions. Falls back to the host SSH agent / <code>~/.ssh/id_coipond</code>.</td>
</tr>
<tr>
<td><code>COIPOND_USER</code> / <code>COIPOND_PASSWORD</code></td>
<td>optional</td>
<td>HTTP basic-auth for the <code>/jobs</code> (Mission Control) dashboard.</td>
</tr>
<tr>
<td><code>COI_BINARY_PATH</code></td>
<td>optional</td>
<td>Path to the <code>coi</code> binary (defaults to <code>coi</code> on <code>PATH</code>).</td>
</tr>
<tr>
<td><code>COIPOND_WORKER_STALL_MINUTES</code></td>
<td>optional</td>
<td>Sets <code>worker_stall_minutes</code> in <code>config/coi.yml</code> (default <code>30</code>), the stall window of the node agent's worker watchdog, in minutes. See Worker Watchdog below.</td>
</tr>
<tr>
<td><code>WEB_CONSOLE_ALLOWED_IPS</code></td>
<td>optional</td>
<td>Development only. Comma-separated extra networks (e.g. <code>192.168.1.0/24</code>) allowed to open the Rails web console, the in-browser debug console of the <code>web-console</code> gem. Localhost is always allowed; unset or empty, only localhost.</td>
</tr>
</tbody>
</table>

!!! note "Multi-machine variables live elsewhere"
    `COIPOND_NODE`, `COIPOND_QUEUES`, `COIPOND_PUBLIC_URL`, and `COIPOND_PUBLIC_PORT` are covered in [Running Across Multiple Machines](../Operations/Multiple-Machines.md). On a single machine you do not need any of them.

## Secrets That Reach The Container

CoiPond does **not** blanket-forward the host environment into session containers. A container receives only:

- `PATH` (from the container's own login shell) and `HOME`,
- the internal `COIPOND_*` control-plane variables, and
- exactly the variables named in the profile's `forward_env` allow-list, whose **values** come from CoiPond's own env-var store (a single flat namespace of name -> encrypted value).

So a secret is only ever visible to a session if a profile explicitly opts its name in. Nothing else from the host process crosses the boundary. Store the value once in CoiPond's env-var UI, and list its **name** in the `forward_env` of the profiles that should have it. Access is decided by **which profile a node picks**, not by the workflow. See [Network Profiles](Network-Profiles.md) for how `forward_env` pairs with the network policy in the same coi profile.

## Job Queues

CoiPond separates jobs by whether they touch a container/Incus, so a control plane with no Incus can run a worker without ever being handed a job it cannot execute. `COIPOND_QUEUES` controls which queues a worker consumes; unset means "all queues" (correct for one machine). See [Running Across Multiple Machines](../Operations/Multiple-Machines.md) for the full queue model.

## Worker Watchdog

Solid Queue's supervisor replaces a worker process that exits, but not one whose threads hang: the hung worker stays registered and its claimed jobs stay "running". On a single machine, the node agent (`bin/node_agent`) checks for this once every 60 seconds.

Each Solid Queue worker is judged on its own queues. A machine runs more than one worker, for example, when `COIPOND_QUEUES` lists `sessions:unplaced`, which gets a worker of its own (see [The Queue String](../Operations/Multiple-Machines.md#the-queue-string)). A worker counts as stalled when the database is reachable and jobs in its queues have waited `worker_stall_minutes` (default 30, set with `COIPOND_WORKER_STALL_MINUTES`) while it started no job and no job in those queues finished or failed. Then the watchdog takes these steps:

1. It releases the worker's claimed jobs back to ready, so the replacement worker runs them again.
2. It kills the worker with SIGKILL. The Solid Queue supervisor starts a replacement.
3. It records a `WorkerStall` error on the <code>/admin/errors</code> page (one record per host).

It does not judge jobs in paused queues, workers on other hosts, or workers registered less than `worker_stall_minutes` ago, so a replacement gets a full window.

The watchdog also kills a worker process that is frozen completely (its heartbeat stops too), once the process has run and jobs in its queues have waited at least `worker_stall_minutes` and no healthy worker serves those queues. Solid Queue may already have failed that process's claimed jobs. The watchdog releases any jobs the process still holds.

`bin/dev` and the `coipond-agent.service` systemd user service (installed by `bin/install-services`) run the agent. A machine started from `Procfile.controlplane` runs no agent, so it has no watchdog.

## Database

CoiPond sets connection timeouts in `config/database.yml`, in the `default` block, so every environment uses them. Wherever `DATABASE_URL` is set, a query parameter in it overrides the setting of the same name (for example `?connect_timeout=10`). This works for every setting below except `idle_in_transaction_session_timeout`.

<table>
<thead>
<tr>
<th>Setting</th>
<th>Value</th>
<th>Effect</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>connect_timeout</code></td>
<td><code>5</code></td>
<td>Connecting to an unreachable host fails after 5s.</td>
</tr>
<tr>
<td><code>keepalives</code>, <code>keepalives_idle</code>, <code>keepalives_interval</code>, <code>keepalives_count</code></td>
<td><code>1</code>, <code>30</code>, <code>10</code>, <code>3</code></td>
<td>An idle or waiting socket is probed after 30s, 3 probes 10s apart, so a database host that stops responding is detected in 60s.</td>
</tr>
<tr>
<td><code>tcp_user_timeout</code></td>
<td><code>60000</code> (ms)</td>
<td>Keepalives do not fire while sent data is unacknowledged (a query sent to a dead host). This caps that case at 60s.</td>
</tr>
<tr>
<td><code>idle_in_transaction_session_timeout</code> (under <code>variables</code>)</td>
<td><code>5min</code></td>
<td>The server ends a session left idle inside an open transaction and releases its row and advisory locks.</td>
</tr>
</tbody>
</table>

When the connection to the database is lost (host loss, failover, network partition), the query raises `ActiveRecord::ConnectionFailed` within about a minute. A Solid Queue job that hits the error is recorded as a failed execution. The worker process stays up, and the connection pool recovers when the database comes back.

CoiPond sets no global `statement_timeout`.
