# Network Profiles

Network access for a session's container is controlled by the `[network]` section of the coi profile assigned to the node that runs it; when that profile sets no `mode`, the mode comes from the profile it inherits from or the coi config (see [Modes](#modes)). This page covers four modes, how to set a policy, worked examples, and best practices.

There is no separate "network profile" object to manage; network policy is one part of the coi profile, alongside resource limits, security, mounts, and tool config.

coi enforces the policy at the container's network layer (nftables), so it holds regardless of what the agent tries to do. When coi cannot use nftables (see [Deployment Requirements](../Internals/How-CoiPond-Uses-Coi.md#deployment-requirements)), the launch fails with an error and coi deletes or stops a container this launch started. Of the modes on this page, only `open` and `learn` with `block_metadata_endpoint = false` start without nftables (see [Modes](#modes)).

## Modes

This page describes four `[network]` modes:

- **open** - unrestricted access, except cloud metadata endpoints (`169.254.0.0/16`). Set `block_metadata_endpoint = false` in `[network]` to reach them. When coi cannot use nftables, or `[network]` sets `use_sudo = false`, coi cannot block them: the launch fails with an error and coi deletes or stops a container this launch started. With `block_metadata_endpoint = false`, `open` starts without nftables; a project `.coi/config.toml` cannot set it to `false`.
- **restricted** - blocks private networks (RFC1918 `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and `100.64.0.0/10`, the CGNAT range where Tailscale, Headscale and NetBird number their peers) and cloud metadata endpoints (`169.254.0.0/16`), but allows the public internet. In `[network]`, `block_private_networks = false` or `allow_local_network_access = true` lifts the private-network block, and `block_metadata_endpoint = false` the metadata block. Two settings open one private address without lifting the block: a private `[[network.hosts]]` entry (see coi [Static Host Entries](https://github.com/coipond/coi/wiki/Static-Host-Entries)) and a resolver in `dns_servers`, on port 53 (see coi [DNS Resolver Pinning](https://github.com/coipond/coi/wiki/Network-Isolation#dns-resolver-pinning-dns_servers)). Use it when a run needs the internet but must not reach your internal network or those peers.
- **allowlist** - only the named domains and `[[network.hosts]]` entries (on their `ports` if set) are reachable; everything else is blocked, including private networks and cloud metadata endpoints (the ranges listed for `restricted`), even when an allowed name resolves there. In `[network]`, `allow_local_network_access = true` opens the private networks, but not the metadata endpoints; `block_private_networks` has no effect in this mode. See coi [Allowlist Mode](https://github.com/coipond/coi/wiki/Network-Isolation#allowlist-mode) for the port limits and for reaching metadata endpoints. Best for credential-sensitive runs (it minimizes where a leaked token could be sent).
- **learn** - filters like `open` and suggests an `allowed_domains` list for `allowlist` from the destinations the container reached. It needs coi v0.19.0 or newer; an older coi rejects the profile. coi never applies the list, and its entries are addresses, not names: review each one before you use it. When coi cannot use nftables (`nft` not installed, no passwordless sudo for it, or `use_sudo = false`), the launch fails with an error and coi deletes or stops a container this launch started; with `block_metadata_endpoint = false` it starts without nftables and then records nothing. See coi [Learn Mode](https://github.com/coipond/coi/wiki/Network-Isolation#learn-mode) for what it records and where coi prints the list.

coi has a fifth mode, `none`: allowlist mode with no outbound network beyond the gateway's DHCP and ping (see coi [None Mode](https://github.com/coipond/coi-wiki/blob/master/Security/Network-Isolation.md#none-mode)). A CoiPond profile cannot set it: CoiPond checks each profile against a fixed coi schema that does not accept `none` (see [Coi Profiles](Coi-Profiles.md)). A session can still run in `none` when the mode comes from the coi config rather than the profile and the installed coi has the mode.

coi's built-in default is **restricted**. A profile whose `[network]` block sets no `mode` (including one with no `[network]` block) gets the mode of the profile it inherits from (`inherits`), if that one sets it; otherwise the mode of the merged coi config: the built-in `restricted`, then `~/.coi/config.toml`, the current directory's `.coi/config.toml`, and the file `$COI_CONFIG` points at. When the workspace is not the current directory (`-w` or an alias), coi then applies the workspace's `.coi/config.toml` on top. A project `.coi/config.toml` (current directory or workspace) cannot set `open` or `learn`, and can only keep or tighten the network mode in force when the installed coi has that rule.

## Setting It

Network policy lives in a coi profile, which you manage under **Coi Profiles** in the UI (or seed on disk). Two ways to apply a policy to a workflow:

1. **Give the node a profile that has the `[network]` block you want.** Each workflow node can pick a coi profile; nodes that do not pick one fall back to the seeded **default** profile (no `[network]` block, so it gets its mode from the coi config, see [Modes](#modes)).
2. **Edit the profile TOML directly** to add or change the `[network]` section, then assign that profile to the node(s).

Because the whole profile is just TOML, you can keep a small library of profiles (for example an `open` profile and a locked-down `github-anthropic` allowlist profile) and pick the right one per node.

## Example: A GitHub + Anthropic Allowlist Profile

```toml
[network]
mode = "allowlist"
allowed_domains = [
  "github.com",
  "api.github.com",
  "codeload.github.com",
  "raw.githubusercontent.com",
  "objects.githubusercontent.com",
  "release-assets.githubusercontent.com",
  "api.anthropic.com",
  "platform.claude.com",
]

[tool]
name = "claude"
permission_mode = "bypass"
```

Assign this profile to a node and it opens only the hosts in the list. A hostname entry covers that exact hostname only, not its subdomains, so a GitHub host outside the list needs its own entry: `uploads.github.com`, where the API sends release-asset uploads, and `gist.github.com` are two you may need to add. Everything else is blocked, apart from what the coi config adds: the example sets no other `[network]` key, so a `[[network.hosts]]` entry in `~/.coi/config.toml` stays reachable, and `allow_local_network_access = true` there opens the private networks (see [Modes](#modes)).

## Example: Restricted (Internet, But No Internal Network)

```toml
[network]
mode = "restricted"
```

## Best Practices

- **Default to allowlist in production.** It is the single biggest lever on blast radius and credential safety; reserve `open` for experimentation.
- **Do not list DNS resolvers in allowlists.** Allowlist mode blocks all DNS from the container, listed resolvers included. coi resolves each allowed hostname on the host and writes the addresses to the container's `/etc/hosts`. See the coi [Network Isolation](https://github.com/coipond/coi/wiki/Network-Isolation#important-for-allowlist-mode) page.
- **One profile per external service.** Keep focused profiles (a GitHub profile, an internal-API profile) and compose your fleet by assigning the right one per node.
- **Pair with `forward_env`.** The network policy limits where a run can talk; `forward_env` (also in the profile) limits which secrets it even has. See [Configuration](index.md) for how the env-var store and `forward_env` work. Use both for credential-sensitive automation.

## Notes

- Network policy, like everything else in a coi profile, is applied when the session container is launched via `coi shell --profile`; there is no separate configuration step. The workspace `.coi/config.toml` can also set the mode (see [Modes](#modes)).
- coi caches DNS resolutions for allowlist mode.
- The seeded system profile ships **without** a `[network]` block, so it gets its mode from the coi config (see [Modes](#modes)); lock it down by assigning a stricter profile.
