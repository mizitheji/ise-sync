# 🔄 ise-sync

Sync ERS-managed config objects between any number of Cisco ISE nodes that have **no shared deployment relationship**. Everything here is HTTPS calls to the ERS admin API — the same class of traffic the GUI uses. It never touches the `repository` / config-restore CLI path, so **no node ever reboots** 🚫🔁, in either sync direction.

Works with ISE **3.x** (ERS resources) and **3.1+** (policy sets via Open API).

---

## 🚀 Quick start

```bash
git clone https://github.com/mizitheji/ise-sync.git
cd ise-sync
pip install -r requirements.txt
cp config.example.yaml config.yaml   # edit with your node details
cp .env.example .env                 # fill in your credentials
```

Enable ERS on each node: **Administration › Settings › ERS Settings › Enable ERS for Read/Write**. Use a dedicated ERS-enabled admin account, not your personal login. 🔐

---

## 🖥️ Adding your nodes

Open `config.yaml` and add one entry per ISE node under `nodes:`. You can define **as many nodes as you like** — any two can be compared or synced:

```yaml
nodes:

  hq-pan:
    base_url: "https://ise-hq-pan.example.com"
    env_prefix: "ISE_HQ"       # reads ISE_HQ_USER / ISE_HQ_PASS
    verify_ssl: false

  dr-standalone:
    base_url: "https://ise-dr.example.com"
    env_prefix: "ISE_DR"       # reads ISE_DR_USER / ISE_DR_PASS
    verify_ssl: false

  lab:
    base_url: "https://ise-lab.example.com"
    env_prefix: "ISE_LAB"      # reads ISE_LAB_USER / ISE_LAB_PASS
    verify_ssl: false

  # ➕ add more nodes here — no limit
```

`verify_ssl` **defaults to `true`** when omitted. Set it to `false` only for self-signed lab nodes, or point `ca_bundle: "/path/to/ca.pem"` at your internal CA.

The `env_prefix` field controls which environment variables are read for credentials. A node with `env_prefix: "ISE_SITEB"` reads `ISE_SITEB_USER` and `ISE_SITEB_PASS`.

---

## 🔑 Credentials

Credentials are **never stored in config.yaml** — they come from environment variables.

**💡 Automatic `.env` loading:** Copy `.env.example` to `.env` and fill in your passwords. `ise-sync` automatically reads `.env` on startup if present in your current working directory.

You can also export them manually or source your file:

```bash
# Sourcing .env directly (each line uses export KEY=VALUE):
source .env

# Or export in your shell session:
export ISE_HQ_USER=ise-api-account
export ISE_HQ_PASS='your-password'
export ISE_DR_USER=ise-api-account
export ISE_DR_PASS='your-password'
```

| Node in config | `env_prefix` | Variables read |
|---|---|---|
| `hq-pan` | `ISE_HQ` | `ISE_HQ_USER` / `ISE_HQ_PASS` |
| `dr-standalone` | `ISE_DR` | `ISE_DR_USER` / `ISE_DR_PASS` |
| `lab` | `ISE_LAB` | `ISE_LAB_USER` / `ISE_LAB_PASS` |

---

## 🛠️ Usage

### ⭐ Everyday use

Set your usual direction once in `config.yaml`:

```yaml
defaults:
  from: hq-pan
  to: dr-standalone
  include_advanced: false   # true = always include policy sets + internal users
```

Then a sync is one command:

```bash
python -m ise_sync sync
```

It fetches both nodes, shows the plan, and asks **`Apply these changes to 'dr-standalone' now? [y/N]`**. Press Enter (or anything but `y`) and nothing is written.

| Flag | Meaning |
|---|---|
| `-f NODE` / `--from NODE` | source node (overrides `defaults.from`) |
| `-t NODE` / `--to NODE` | target node (overrides `defaults.to`) |
| `-a` / `--include-advanced` | also policy sets + internal users (`--no-include-advanced` turns it off) |
| `--delete` | also offer to delete objects that exist only on the target (asks separately) |
| `--apply` | apply without asking — for scripts and cron |
| `-y` | with `--delete`: skip the deletion prompt |

```bash
python -m ise_sync sync -a                   # include policy sets + internal users
python -m ise_sync sync -f dr-standalone -t hq-pan   # other direction
python -m ise_sync sync --delete             # also clean up extras on the target
```

When there is no terminal (cron, CI, piped output), `sync` without `--apply` only prints the plan, as before.

### 🔍 diff — read-only, never writes anything

```bash
python -m ise_sync diff                      # uses defaults
python -m ise_sync diff -f hq-pan -t lab     # any two nodes from config.yaml
```

### 🤖 Scripts, cron and CI

```bash
python -m ise_sync diff --exit-code          # rc 2 = drift found
python -m ise_sync sync --apply              # push creates/updates, no prompt
python -m ise_sync sync --apply --delete -y  # ...and delete extras, no prompt
```

Exit codes: `0` ok · `1` error or any failed create/update/delete · `2` drift (`diff --exit-code` only).

### ⚡ Performance

Per-object detail requests run concurrently (default 8 per node) and both nodes are fetched at the same time, over pooled keep-alive connections. GETs retry with backoff on 429/5xx; writes are never auto-retried. Tune with `max_workers` in `config.yaml` or `--workers N` (`--workers 1` = fully sequential).

### 📦 pull — snapshot a node to JSON

```bash
# export one node's full config to a JSON file (useful for git-tracked audit trail)
python -m ise_sync pull --out snapshots/hq-pan.json             # node = defaults.from
python -m ise_sync pull --node dr-standalone --out snapshots/dr.json
git add snapshots/ && git commit -m "ISE snapshot $(date -I)"
```

### 🧩 Policy sets (opt-in)

Add `-a` (`--include-advanced`) to include top-level policy set containers (name, rank, condition, state) and internal users. Read the [Policy Sets](#-policy-sets) section before applying with this flag. ⚠️

```bash
python -m ise_sync diff -a
python -m ise_sync sync -a
```

### 📋 Example diff output

```text
╔════════════════════════════════════════════════════════╗
║                hq-pan  →  dr-standalone                ║
╚════════════════════════════════════════════════════════╝

────────────────────────────────────────────────────
  Network Device Groups
    ✚ create 1   ~ update 1   · 1 unchanged
    ✚  Device Type#All Device Types#Firewall
    ~  Device Type#All Device Types#Switch  (1 field group differ)
    ?  1 extra in target  (not touched — review manually)
       •  Location#All Locations#Legacy-DC

────────────────────────────────────────────────────
  Authorization Profiles
    ✚ create 1   ~ update 0   · 1 unchanged
    ✚  Contractors_Quarantine

────────────────────────────────────────────────────
  Network Devices
    ✚ create 0   ~ update 0   · 1 unchanged
    ✔  in sync

────────────────────────────────────────────────────
  DRY RUN  ✚ 2 to create  ~ 1 to update  ? 1 extra in target
  Re-run with --apply to push changes.
```

---

## 📚 What gets synced

Objects are matched **by name** (not internal UUID) — two independently-built ISE nodes never share UUIDs for the same logical object. `sync_resources` in `config.yaml` controls which ERS object types are in scope, in dependency-safe order:

| Resource | ERS type | Notes |
|---|---|---|
| Network Device Groups | `networkdevicegroup` | parent of Network Devices |
| Identity Groups | `identitygroup` | |
| Endpoint Groups | `endpointgroup` | |
| Downloadable ACLs | `downloadableacl` | |
| Authorization Profiles | `authorizationprofile` | |
| Network Devices | `networkdevice` | |
| Allowed Protocols | `allowedprotocols` | referenced by policy sets (`serviceName`) |

`internaluser` (Internal Users) is opt-in via `--include-advanced`, not part of the default table above — see Safety notes. 🔒

**🔒 Passwords are never synced.** ERS never returns a user's password, and ISE requires one to create a user, so `--apply` **skips** internal users that are missing on the target and lists them in a warning. Either create them in the GUI, or give a temporary password explicitly:

```bash
export ISE_SYNC_TEMP_PW='Str0ng-Temp-Passw0rd!'    # or put it in .env; must meet the target's password policy
python -m ise_sync sync --from hq-pan --to dr-standalone --include-advanced --apply \
    --new-user-password-env ISE_SYNC_TEMP_PW
```

Users created this way get that password and are flagged to change it at next login. Updates to existing users never touch passwords.

**🗑️ Deletions are opt-in, verified, and interactive.** Objects in the target that have no matching source object appear as "extra in target" and are left untouched by default (`--apply` only creates and updates). To delete extra target objects:
- Both `--apply` **and** `--delete` must be passed:
  ```bash
  python -m ise_sync sync --from hq-pan --to dr-standalone --apply --delete
  ```
- **Pre-deletion verification:** Before any delete requests are executed, `ise-sync` displays a dedicated verification table detailing all objects marked for deletion (grouped by resource type with object name and ID).
- **Interactive confirmation:** Prompts `Are you sure you want to permanently delete these N object(s)? [y/N]`. If declined or interrupted, no objects are touched.
- **Auto-confirm (`-y` / `--yes`):** Pass `-y` or `--yes` alongside `--delete` to bypass the interactive prompt for automated/CI scripts.
- **Reverse dependency order:** Deletions execute in reverse dependency order (child `network_devices` are deleted before parent `network_device_groups`) to prevent ISE dependency errors.
- **Built-in safety protections:** System fallback objects (like ISE's built-in `Default` policy set) and local ISE administrator accounts are automatically shielded from deletion.

**🚫 Active Directory is hard-blocked.** `activedirectory` is rejected in code (`resources.py → BLOCKED_RESOURCES`) regardless of `config.yaml` — domain join state (machine account, site/DC affinity, trust) is node-local, and pushing one node's AD config onto another can break its domain join outright.

Objects matching `exclude_name_patterns` (regex) are skipped in both source and target:

```yaml
exclude_name_patterns:
  - "^DR-LOCAL-.*"    # skip anything named DR-LOCAL-<anything>
  - "^LAB-.*"         # skip all lab-prefixed objects
```

---

## 🧩 Policy sets

Confirmed working on ISE **3.1+** via Open API (not ERS — policy sets have never been ERS objects):

```
GET/POST /api/v1/policy/network-access/policy-set
GET/POST /api/v1/policy/device-admin/policy-set
```

Enable Open API separately: **Administration › System › Settings › API Settings › API Service Settings**.

**✅ What `--include-advanced` covers:** the policy set *container* — name, rank (evaluation order), top-level condition, service name, enabled/disabled state.

**⛔ What it deliberately does NOT cover:** the authentication and authorization *rules* nested inside each set. Auto-pushing rule changes is where this tool stops: rule order and exception handling are the highest blast-radius part of ISE to get wrong via a blind automated push.

**🛡️ Built-in "Default" policy set:** Every ISE deployment has a permanent, system-managed fallback policy set named `Default`. It matches all traffic without conditions and is pinned to the bottom of the list. `ise-sync` automatically protects `Default`: its rank is managed dynamically by ISE as you add/reorder custom sets, so `ise-sync` ignores artificial rank differences on `Default` and avoids sending invalid or destructive updates against the system fallback.

**🔢 Evaluation order:** ranks are compared *relatively* — adding one set on the source doesn't flag every set below it as changed. On `--apply`, new sets are created and then the target's order is fixed to match the source, one move at a time. The order is then re-read and checked. Sets that exist only on the target stay directly below the set that currently precedes them.

**➡️ Safe order:** sync the default resources first (NDGs, identity groups, authz profiles, ACLs, network devices) — policy sets reference those by name, so getting the flat objects in sync first avoids dangling references on the target.

---

## ⚠️ Safety notes

- `sync` is read+diff by default — `--apply` is the only thing that writes. Nothing pushes without that explicit flag. 🛡️
- Run `diff` in **both directions** before your first `--apply`. With two independently-managed nodes it's easy to have drifted in both directions rather than cleanly one way. 🔄
- `internal_users` and policy sets are opt-in via `--include-advanced` — not touched by a plain `diff`/`sync`. 🧩
- Coloured output is on when stdout is a terminal. `NO_COLOR=1` forces it off, `FORCE_COLOR=1` forces it on. 🎨
- `deepdiff` is used for field-level comparison so you see *why* something is flagged as changed, not just that it is. 🔎

---

## 🗂️ Project layout

```
ise-sync/
├── config.example.yaml   ← template — copy to config.yaml and edit
├── config.yaml           ← your local config (gitignored)
├── requirements.txt
└── ise_sync/
    ├── cli.py            ← entry point (diff / sync / pull commands)
    ├── client.py         ← ISE ERS + Open API HTTP client
    ├── diff.py           ← diff engine + output formatting
    ├── resources.py      ← registry of syncable resource types
    └── colours.py        ← ANSI colour helpers
```

---

## ✅ Requirements

- Python 3.9+ 🐍
- ISE 3.x with ERS enabled
- ISE 3.1+ for policy set support (`--include-advanced`)

```
requests>=2.31.0
PyYAML>=6.0
deepdiff>=6.7.0
```
