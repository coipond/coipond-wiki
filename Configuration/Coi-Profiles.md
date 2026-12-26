# Coi Profiles

A coi profile is the TOML document that decides what a session's container gets: its resource limits, network policy, security, mounts, and tool config. A workflow node picks one profile, and the container for that node's sessions is built from it. This page covers what a profile controls, what CoiPond adds on top per session, and a full example. For the egress modes, see [Network Profiles](Network-Profiles.md); for the profile fields, see the coi [Profiles](https://github.com/coipond/coi/wiki/Profiles) page.

## How A Node Picks A Profile

Each workflow node sets its own `coi_profile`, so a credentialed step and a sandboxed step can run in the same workflow under different profiles. A node that picks none falls back to the seeded **default** profile. You manage profiles under **Coi Profiles** in the UI; each is a TOML document you can edit directly. To pick the right profile per node, see [Tips and Best Practices](../Building-Workflows/Tips-and-Best-Practices.md).

## What A Profile Controls

The sections a CoiPond operator sets most often:

<table>
<thead>
<tr>
<th>Section</th>
<th>What it controls</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>[container]</code></td>
<td><code>persistent = true</code> makes a node reuse its container when a run visits it again. Reuse across runs also needs <strong>Keep runs on one machine</strong> in the workflow settings (or persistent storage, which implies it). <code>/workspace</code> is not kept with the container.</td>
</tr>
<tr>
<td><code>[limits.*]</code></td>
<td>CPU, memory, disk, process count, and run-time limits.</td>
</tr>
<tr>
<td><code>[network]</code></td>
<td>Egress policy. See <a href="Network-Profiles.md">Network Profiles</a> for the modes. A profile whose <code>[network]</code> block sets no <code>mode</code> (including no <code>[network]</code> block) takes its mode from the profile it inherits from, if that one sets it, otherwise from the coi config; coi's built-in default is <code>restricted</code>.</td>
</tr>
<tr>
<td><code>[security]</code></td>
<td><code>additional_protected_paths</code> adds read-only paths on top of coi's defaults. Each path is relative to the workspace root and is protected only when it exists when the session starts; coi skips an absent one.</td>
</tr>
<tr>
<td><code>[[mounts]]</code></td>
<td>Extra host directories to mount into the container.</td>
</tr>
<tr>
<td><code>[tool]</code></td>
<td>Which tool to run (<code>name</code>) and how (<code>permission_mode</code>: <code>bypass</code> or <code>interactive</code>). For Claude, <code>[tool.claude]</code> sets <code>model</code> and <code>effort_level</code>; a set <code>effort_level</code> locks the level for the session. A value the profile leaves unset comes from its parent profile or the coi config; only when none of them sets it does the default apply - <code>bypass</code> for <code>permission_mode</code>, the tool's own for <code>model</code> and <code>effort_level</code>.</td>
</tr>
</tbody>
</table>

The coi [Profiles](https://github.com/coipond/coi/wiki/Profiles) page documents the profile fields, but it is not exhaustive and can list a field that CoiPond's fixed schema rejects. coi rejects a profile with a key or value its schema does not know, and CoiPond checks each profile against a fixed coi schema (see the version note in [Getting Started](../Getting-Started/index.md)). `coi validate profile <path>` checks a profile against the schema built into the installed coi, which can be newer than the one CoiPond uses, so a pass does not prove CoiPond accepts the profile.

## What CoiPond Adds Per Session

CoiPond renders a fresh profile for each session from the node's base profile plus a set of session overlays. You do not put these in the profile yourself:

- the `/workspace` mount, bound to the run's workspace,
- the `/storage` mount, when persistent storage is on,
- the host git identity,
- the host timezone, and
- the image alias, chosen from the node or workflow.

The node's base profile is the source; the rendered profile is written per session and launched with `coi shell --profile`. See [How CoiPond Uses Coi](../Internals/How-CoiPond-Uses-Coi.md).

## Full Example

A profile that combines these settings: a persistent container with CPU and memory limits, a process cap, an allowlist network, and Claude with a locked effort level.

```toml
[container]
persistent = true

[limits.cpu]
count = "4"

[limits.memory]
limit = "8GiB"

[limits.runtime]
max_processes = 2000

[network]
mode = "allowlist"
allowed_domains = [
  "github.com",
  "api.github.com",
  "api.anthropic.com",
]

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"
```

## See Also

- [Network Profiles](Network-Profiles.md) - the egress modes and how to set a policy
- [Configuration](index.md) - environment variables and the secrets that reach a session
- [Tips and Best Practices](../Building-Workflows/Tips-and-Best-Practices.md) - choosing a profile per node
- [How CoiPond Uses Coi](../Internals/How-CoiPond-Uses-Coi.md) - the profile-driven launch flow
- coi [Resource and Time Limits](https://github.com/coipond/coi/wiki/Resource-and-Time-Limits)
- coi [Network Isolation](https://github.com/coipond/coi/wiki/Network-Isolation)
- coi [Security Best Practices](https://github.com/coipond/coi/wiki/Security-Best-Practices)
