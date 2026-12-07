# Getting Started

This page takes you from an empty machine to your first running workflow: what to install, how to boot CoiPond for development, and a step-by-step first workflow.

## Prerequisites

CoiPond shells out to the **`coi`** binary for every container operation (it never talks to `incus` directly), so you need Incus and coi installed. coi needs Incus 6.1 or newer; Ubuntu ships 6.0.x, which is too old. coi's install script installs coi. On Ubuntu/Debian, when Incus is missing or older than 6.1, it offers to install or upgrade Incus from the Zabbly repository. It asks first; an unattended run (no terminal, `CI=true` or `NONINTERACTIVE=1`) does this only with `COI_ASSUME_YES=1`:

```shell
curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash   # coi (or grab a release binary)
```

For other distros, or to set up Incus by hand, see the coi [Linux Setup Guide](https://github.com/coipond/coi/wiki/Linux-Setup-Guide). Prebuilt binaries: [coi releases](https://github.com/coipond/coi/releases/latest). CoiPond runs `coi` from `PATH`; override with `COI_BINARY_PATH`.

!!! warning "Minimum coi version is `v0.16.0`"
    CoiPond checks profiles against the coi `v0.16.0` profile schema, and an older coi rejects profile keys its own schema does not know. Each node's status page (<code>/admin/nodes/&lt;node&gt;/status</code>) checks this: an older coi release shows as an error, a dev build off an older tag as a warning.

You also need **PostgreSQL 18**. For development, `docker compose up -d` starts one (database only; the app itself runs via `bin/dev`).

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
3. **Add an AI node.** Drop an **ai** node and write its prompt, for example: *"In /workspace, add a CHANGELOG entry for the latest commit and stop."* Wire the trigger's success edge into it.
4. **Pick a coi profile.** The node's coi profile decides isolation, including network access (its `[network]` block). For anything touching git/GitHub and the model API, use a profile with an **allowlist**. The seeded default profile has no `[network]` block, so it gets its mode from the coi config: **restricted** unless your coi config sets another (see [Network Profiles](../Configuration/Network-Profiles.md#modes)).
5. **Run it.** Hit **Run**. Watch the live terminal stream as the agent works. When it finishes, the workflow advances along the node's edges (or ends).
6. **Iterate.** Add a **shell** node before the AI node to set things up (checkout, install), an **approval** node after it to gate merges, or a failure edge to a notification step.

For what each node does in depth, see [Node Types](../Building-Workflows/Node-Types.md).

!!! tip "Prompt for a clean finish"
    start with a tiny, unambiguous prompt that ends in "and stop" so the first run finishes cleanly, then grow from there.
