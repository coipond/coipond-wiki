# FAQ

Short answers to the questions people ask most often about CoiPond.

## Questions and Answers

- **Do I have to use Claude?** No. CoiPond is agent-agnostic; Claude Code and Aider ship today, behind a small adapter layer. See [Architecture](../Internals/Architecture.md).
- **Does anything leave my machines?** What an agent session can send depends on its network mode: the mode comes from the session's coi profile, or from the coi config when the profile and any profile it inherits from set none, and it is `restricted` unless one of them sets another. By default `restricted` blocks private networks and cloud metadata endpoints and allows the public internet, so the agent can reach any public host, not only its model provider; an `allowlist` profile limits a session to the hosts you list. Some `[network]` settings, in the profile or in the coi config, narrow or lift these limits (see [Network Profiles](../Configuration/Network-Profiles.md) and the coi [Network Isolation](https://github.com/coipond/coi/wiki/Network-Isolation) page). There is no CoiPond SaaS; orchestration state lives in your PostgreSQL.
- **Can it run on a single machine?** Yes - that is the default. The control-plane/worker split only matters once you add a second machine.
- **What starts a workflow?** A manual click, a cron schedule, an inbound webhook, or the completion of another workflow. See [Triggers](../Building-Workflows/Triggers.md).
- **Where do workflows live?** As CNCF Serverless Workflow v1.0 documents, so they are portable and version-controllable.
