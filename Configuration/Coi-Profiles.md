# Coi Profiles

A coi profile is the TOML document that decides what a session's container gets: its resource limits, network policy, security, mounts, and tool config. A workflow node picks one profile, and the container for that node's sessions is built from it. This page covers what a profile controls, what CoiPond adds on top per session, and a full example. For the egress modes, see [Network Profiles](Network-Profiles.md); for the profile fields, see the coi [Profiles](https://github.com/coipond/coi/wiki/Profiles) page.

## How a Node Picks a Profile

Each workflow node sets its own `coi_profile`, so a credentialed step and a sandboxed step can run in the same workflow under different profiles. A node that picks none falls back to the seeded **default** profile. You manage profiles under **Coi Profiles** in the UI. To pick the right profile per node, see [Tips and Best Practices](../Building-Workflows/Tips-and-Best-Practices.md).

## What a Profile Controls

The table below shows some of the sections a profile can have. `forward_env`, which decides which stored variables reach a session, is another profile key; see [Configuration](index.md).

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
<td>CPU, memory, disk, and run-time limits: <code>[limits.cpu]</code>, <code>[limits.memory]</code>, <code>[limits.disk]</code>, and <code>[limits.runtime]</code> (which also caps the process count). See coi <a href="https://github.com/coipond/coi/wiki/Resource-and-Time-Limits">Resource and Time Limits</a>.</td>
</tr>
<tr>
<td><code>[network]</code></td>
<td>Egress policy. See <a href="Network-Profiles.md#modes">Network Profiles</a> for the modes; a profile that sets no <code>mode</code> takes it from the profile it inherits from (<code>inherits</code>) or the coi config.</td>
</tr>
<tr>
<td><code>[security]</code></td>
<td><code>additional_protected_paths</code> adds read-only paths on top of coi's defaults. Each path is relative to the workspace root and is protected only when it exists when the session starts; coi skips an absent one. See coi <a href="https://github.com/coipond/coi/wiki/Security-Best-Practices">Security Best Practices</a>.</td>
</tr>
<tr>
<td><code>[[mounts]]</code></td>
<td>Extra host directories to mount into the container: each <code>[[mounts]]</code> entry sets <code>host</code> and <code>container</code>, and an optional <code>readonly</code> (without it the agent can write to the host directory).</td>
</tr>
<tr>
<td><code>[tool]</code></td>
<td>Which tool to run (<code>name</code>) and how (<code>permission_mode</code>: <code>bypass</code> skips the tool's permission prompts, <code>interactive</code> makes it ask before running commands; not every tool honors it, see coi <a href="https://github.com/coipond/coi/wiki/Supported-Tools#permission-mode">Supported Tools</a>). For Claude, <code>[tool.claude]</code> sets <code>model</code> and <code>effort_level</code>; a set <code>effort_level</code> fixes the level so the session cannot change it. A value the profile leaves unset comes from the profile it inherits from or the coi config. A key set in none of these places gets its default: <code>permission_mode</code> is <code>bypass</code>, and Claude uses its own <code>model</code> and <code>effort_level</code>.</td>
</tr>
</tbody>
</table>

coi rejects a profile with a key or value its schema does not know, and CoiPond checks each profile against a fixed coi schema (see the version note in [Getting Started](../Getting-Started/index.md#prerequisites)). The coi [Profiles](https://github.com/coipond/coi/wiki/Profiles) page can list a field that CoiPond's fixed schema rejects. `coi validate profile <path>` checks against the schema built into the installed coi, which can be newer than CoiPond's, so a pass does not prove CoiPond accepts the profile.

## What CoiPond Adds Per Session

CoiPond renders a fresh profile for each session from the node's base profile plus a set of session overlays. You do not put these in the profile yourself:

- the `/workspace` mount, bound to the run's workspace,
- the `/storage` mount, when persistent storage is on,
- the host git identity,
- the host timezone, and
- the image alias, chosen from the node or workflow.

CoiPond launches the rendered profile with `coi shell --profile`. See [How CoiPond Uses Coi](../Internals/How-CoiPond-Uses-Coi.md).

## Full Example

A profile that sets several sections at once:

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
