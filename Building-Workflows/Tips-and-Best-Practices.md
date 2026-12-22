# Tips and Best Practices

Practical guidance for authoring workflows that finish cleanly, stay isolated, and keep secrets least-privilege. Each takeaway leads with the practice.

- **Prompt for a clean finish.** Autonomous AI nodes work best with a clear definition of done. End prompts with an explicit stop condition so the completion detector fires promptly.
- **Lock down the network.** Use a coi profile with an [allowlist](../Configuration/Network-Profiles.md) `[network]` in production; reserve **open** for experimentation. It is the single biggest lever on blast radius and credential safety.
- **Least-privilege secrets.** Env vars are a single flat namespace; a secret reaches a session only if that session's coi profile lists its **name** in [forward_env](../Configuration/index.md). Give credential-carrying profiles only to the nodes that need them, and keep untrusted-code nodes on a profile that forwards nothing.
- **Use persistent nodes for warm containers.** A node whose profile sets `[container] persistent = true` reuses its container when a run visits it again. To reuse it across runs too, turn on **Keep runs on one machine** in the workflow's settings (or persistent storage, which implies it): the home directory survives and the next run resumes the prior conversation (`claude --continue`). `/workspace` belongs to the run, so keep long-lived files in `/storage`. Use ephemeral containers (the default) when each session should start clean.
- **Tune concurrency.** `max_concurrent_executions` (1..10) caps a workflow's parallel runs. Raise it for independent, bursty triggers; keep it low when runs share a scarce resource. When only runs for the same item collide, set a [concurrency key](../Getting-Started/Core-Concepts.md#parallel-runs) instead.
- **Gate the irreversible.** Put an **approval** node before merges and deploys, and route **failure** edges somewhere that notifies you or cleans up rather than leaving a dangling run.
- **Keep prompts idempotent.** Scheduled and webhook runs can fire repeatedly; write instructions that are safe to run again (check before creating a branch or PR, and so on).
- **Build images on every node.** Incus images are local to each machine. A node missing `coi-default` (or a custom image) shows an unhealthy check instead of launching broken sessions.
- **Watch <code>/admin/nodes</code>.** It surfaces an out-of-date `coi` binary, missing images, and stale or draining nodes before those turn into failed runs.
