# Admin and Observability

CoiPond exposes a set of admin surfaces for system health, fleet state, per-node resource usage, and the job queue dashboard. These are where you watch the platform and catch problems before they turn into failed runs.

## Admin Surfaces

- <code>/admin/nodes</code> - the fleet: a row per node (marked Draining when draining) with its Live or Stale status, lanes and reported checks.
- <code>/admin/nodes/&lt;node&gt;</code> - a node's own page, with its **Drain**/**Resume** controls.
- <code>/admin/nodes/&lt;node&gt;/status</code> - per-node status: host checks, container readiness, and orphan cleanup, run on that node; a check result can be up to <code>status_check_cache_seconds</code> old (<code>config/coi.yml</code>, default 60 seconds), and **Re-run checks** runs every check fresh.
- <code>/admin/nodes/&lt;node&gt;/top</code> - per-node "coi top": live container and process resource usage for that node.
- <code>/jobs</code> - the Mission Control dashboard for Solid Queue (basic-auth protected).

For fleet operations, draining nodes, and how the registry reports health across machines, see [Running Across Multiple Machines](Multiple-Machines.md).
