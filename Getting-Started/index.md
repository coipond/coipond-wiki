# Getting Started

This page takes you from an empty machine to your first running workflow: what to install, how to boot CoiPond for development, and a step-by-step first workflow.

## Prerequisites

CoiPond shells out to the **`coi`** binary for every container operation (it never talks to `incus` directly). A single-machine setup installs all of this on one host. A separate control plane launches no session containers: run on a bare host or in Docker, it needs none of Incus, coi, nftables, or tmux; run as a coi container, its host needs coi, Incus and nftables, with no Incus inside the container (see [Deployment](../Operations/Deployment.md)).

You need:

- **Incus 6.1 or newer**, on the machines that run sessions. Ubuntu 24.04 and 26.04 ship 6.0.x, which is too old.
- **coi**, on the machines that run sessions, at least the minimum version in the warning below. CoiPond runs `coi` from `PATH`; override with `COI_BINARY_PATH`.
- **nftables, with passwordless sudo for `nft`**, on the machines that run sessions (see the coi [nftables Setup](https://github.com/coipond/coi/wiki/nftables-Setup)). coi enforces network isolation with nftables, and its default mode is `restricted`, so a default setup needs it. Without nftables a launch fails, except in `open` and `learn` mode with `block_metadata_endpoint = false`. The sudo rule covers `nft` only, not general passwordless sudo. coi's install script asks before installing a missing nftables and before adding the sudo rule, unless the run is unattended (see below).
- **tmux**, on the machines that run sessions. CoiPond runs each agent in a host-side `tmux` pane.
- **PostgreSQL 18**. For development, `docker compose up -d` starts one (database only; the app itself runs via `bin/dev`).
- **Ruby 4.0**.
- **Yarn**, for the front-end build (`yarn install`, then `yarn build && yarn build:css`).
- **SSH agent** on the host (optional, for SSH agent forwarding). Without one, CoiPond falls back to a stored key or `~/.ssh/id_coipond`, if you have either (see [Configuration](../Configuration/index.md)).

Install coi with its install script. On Ubuntu/Debian, when Incus is missing or older than 6.1, it offers to install or upgrade Incus from the Zabbly repository. It asks first; an unattended run (no terminal, `CI=true` or `NONINTERACTIVE=1`) does this only with `COI_ASSUME_YES=1`:

```shell
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash   # coi (or grab a release binary)
```

For other distros, or to set up Incus by hand, see the coi [Linux Setup Guide](https://github.com/coipond/coi/wiki/Linux-Setup-Guide). Prebuilt binaries: [coi releases](https://github.com/coipond/coi/releases/latest).

!!! warning "Minimum coi version is `v0.16.0`"
    CoiPond checks profiles against the coi `v0.16.0` profile schema, and an older coi rejects profile keys its own schema does not know. Each node's status page (<code>/admin/nodes/&lt;node&gt;/status</code>) checks this: an older coi release shows as an error, a dev build off an older tag as a warning.

## Quick Start

```shell
bin/setup --skip-server                                                 # deps + DB
bin/rails runner "Containers::Images::Build.call(image_type: :system)"  # build the base image
bin/dev                                                                 # web + watchers + worker + node agent
```

`bin/dev` runs the web server, the JS/CSS watchers, the Solid Queue worker, and the [per-node agent](../Operations/Multiple-Machines.md#per-node-processes) `bin/node_agent` (see `Procfile.dev`).

Then open <http://localhost:3000>, create a workflow in the editor, and trigger it. Copy `.env.example` to `.env` and fill in the required values (`DATABASE_URL`, `RAILS_MASTER_KEY`, `ANTHROPIC_API_KEY`) first; the rest are optional. See [Configuration](../Configuration/index.md) for the full list of environment variables.

## Your First Workflow

1. **Create a workflow.** From the UI, create a new workflow and open the editor. Give it a name and, optionally, a **system prompt** (standing instructions every AI node inherits).
2. **Add a trigger node.** Drop a **trigger** node - this is the entry point. For your first run, leave it as a manual trigger.
3. **Add a shell node that clones a repo.** The workspace starts empty: nothing clones a repo for you. Drop a **shell** node and write a script that clones one into a subdirectory, for example: `git clone https://github.com/coipond/coi.git /workspace/coi`. Wire the trigger's success edge into it.
4. **Add an AI node.** Drop an **ai** node and write its prompt, for example: *"In /workspace/coi, add a CHANGELOG entry for the latest commit and stop."* Wire the shell node's success edge into it.
5. **Pick a coi profile.** Each node picks its own coi profile, so set it on the clone node and the AI node. The profile decides isolation, including network access (its `[network]` block). For anything touching git/GitHub and the model API, use a profile with an **allowlist**; the clone node then has to allow `github.com`. The seeded default profile has no `[network]` block, so it gets its mode from the coi config: **restricted** unless your coi config sets another, and `restricted` allows the public internet, so with coi's default settings the clone works (see [Network Profiles](../Configuration/Network-Profiles.md#modes)).
6. **Run it.** Hit **Run**. Watch the live terminal stream as the agent works. When it finishes, the workflow advances along the node's edges (or ends). The workspace is deleted when the run ends unless **Retain workspace** is on, so turn it on if you want to look at the edited file afterwards (see [Workspace, Repos, and Context Files](../Building-Workflows/Workflows.md#workspace-repos-and-context-files)).
7. **Iterate.** Add a **shell** node for setup steps (install, tests), an **approval** node after the AI node to gate merges, or a failure edge to a notification step.

For what each node does in depth, see [Node Types](../Building-Workflows/Node-Types.md).

!!! tip "Prompt for a clean finish"
    start with a tiny, unambiguous prompt that ends in "and stop" so the first run finishes cleanly, then grow from there.
