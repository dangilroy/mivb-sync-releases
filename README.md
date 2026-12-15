# MiVB Recording Coverage Sync

`MivbSync.exe` is an unattended Windows tool that keeps ASC Neo recording coverage complete for
a Mitel MiVoice Business (MiVB) estate. Every night it logs in to each MiVB controller over SSH
(read-only) and reads its users and extensions. It compares every extension with the monitor
points in ASC Neo, creates the ones that are missing, and reports anything it must not change.

This repository holds the published releases only. Download the latest from
[Releases](../../releases/latest). Installed copies update themselves from here (see
[Updates](#updates)).

> **Upgrading from 0.6 or earlier:** 0.7.0 reads each MiVB directly over SSH; the ESM Scheduler
> CSV exports and the SFTP server are no longer used. Before 0.7.0 reaches a site, add `host` to
> every controller and store its root password (open the setup window, fill in Host and Root
> password per controller, Connect, Save, then Install / Update task). Or keep the site on
> 0.6.1 with `pin = "0.6.1"` under `[update]` until you can.

- [How it works](#how-it-works)
- [What you need](#what-you-need)
- [Install](#install)
- [Set up with the setup window](#set-up-with-the-setup-window)
- [Check the installation](#check-the-installation)
- [The nightly task](#the-nightly-task)
- [First runs (pilot)](#first-runs-pilot)
- [Reading the results](#reading-the-results)
- [Updates](#updates)
- [Configuration reference](#configuration-reference)
- [Command reference](#command-reference)
- [Troubleshooting](#troubleshooting)

## How it works

```
each MiVB (SSH, read-only) -> MivbSync.exe (nightly) -> ASC Neo (REST) -> report
```

For each configured MiVB controller, every run:

1. Logs in to the controller's MSL host over SSH as root and copies, to memory only, the tables
   that list its users and numbers and the nightly `DEVICE_PROFILE` and hunt group forms. It
   runs three fixed, read-only commands and never writes anything to the MiVB.
2. Checks the read: it must be complete, the nightly save recent, and the number count not
   sharply smaller than last time.
3. Reads the monitor points from ASC Neo.
4. Creates an **active monitor point** under the controller's integration for every extension
   that has none. This is the only thing it writes to Neo.
5. Flags what it must not change: monitor points Neo has but no MiVB does, extensions under the
   wrong integration, inactive monitor points.
6. Writes a report (text, HTML and JSON) and a log.

It is built to fail safe. A MiVB that cannot be reached or read, an old nightly save or a much
smaller number count is never read as "these extensions were removed", and nothing is deleted
from Neo. (The one exception is the optional `reassign_mode = "move"`.)

> An active monitor point does not by itself guarantee that calls are recorded. Recording still
> depends on the recording plan and licences in ASC Neo. "Covered" here means an active monitor
> point under the integration.

## What you need

- **A Windows server or VM** (the "sync host") with:
  - HTTPS to the ASC Neo server (`https://<server>/ASCWebService/rest`);
  - SSH (port 22) to every primary MiVB controller's MSL address;
  - outbound HTTPS to GitHub for self-updates (see [Updates](#updates)). A proxy can be set
    with the `HTTPS_PROXY` environment variable.
- **Local administrator rights** on the sync host, to install the scheduled task. The task runs
  as SYSTEM, so no service account or stored Windows password is needed.
- **An ASC Neo account**: a superuser of the System Provider tenant. Under System Configuration >
  Tenants > System > tab "Web Service", turn on the master switch and the MonitorPoint methods
  (importing and exporting monitor points).
- **The MSL root password of each primary MiVB controller.** The files the tool reads are only
  readable by root. It only reads.

## Install

1. Download `MivbSync.exe` and `config.example.toml` from the
   [latest release](../../releases/latest). Optionally check the exe against `SHA256SUMS.txt`:
   `Get-FileHash MivbSync.exe` in PowerShell.
2. Put both files in a folder, for example `C:\Program Files\MivbSync\`.
3. Create the data folder `C:\ProgramData\MivbSync` (the default `data_dir`). If you choose
   another folder, give SYSTEM Modify rights on it.

You don't need to copy `config.example.toml` to `config.toml` by hand: the setup window creates
`config.toml` from it.

## Set up with the setup window

Double-click `MivbSync.exe`, or run `MivbSync.exe setup`. Accept the UAC prompt: installing the
scheduled task needs an administrator. Each panel's header shows its state: a green tick when it
is done, amber for what is still to do, red when a connection failed. Once a section is saved
and good it locks (greyed out) so it cannot be changed by accident: click **Edit** in its
header to change it; **Save** locks it again.

1. **Customer**: the customer name, shown in reports.
2. **ASC Neo**: server (a host name, `host:port` or a URL), username and password. Click
   **Connect**. A successful connect also reads the integration names from Neo for the next panel.
3. **Controllers**: one row per **primary** MiVB controller.
   - **Name**: a label for the controller, used in reports and logs.
   - **Host**: the controller's MSL address. The tool logs in as root on port 22.
   - **Root password**: the MSL root password for that host. A stored password shows as
     `********`.
   - **Integration** is the ASC Neo integration its extensions belong to. Pick it from the list,
     or type it exactly as in Neo. Several controllers may share one integration.
   - **Element id**: leave it blank unless one MiVB lists numbers homed on other controllers
     (see [Configuration reference](#configuration-reference)).

   Click **Connect**: it reads every controller as the nightly run would and logs, per
   controller, how many extensions it would record and how many each filter drops. The first
   Connect to a controller remembers its SSH host key; the nightly task refuses a controller
   whose key it has not seen, and every run refuses one whose key has changed. So Connect each
   controller once before the first nightly run, and compare the logged `SHA256:` fingerprint
   with the MiVB administrator's.
4. **Save**. The whole file is checked before it is written, and the previous version is kept
   as `config.toml.bak`. Passwords go into Windows Credential Manager, never into the file.
5. **Scheduled task**: choose the time (default 02:00), then click **Install / Update task**.
   This also copies the saved passwords to SYSTEM, which runs the task. Any time after the
   MiVB's 23:00 nightly save works.

Every other setting (safety limits, filters and so on) lives in `config.toml` (see
[Configuration reference](#configuration-reference)). There is also a console version of the
setup: `MivbSync.exe setup --no-gui`.

## Check the installation

Open a command prompt in the install folder and run:

```
MivbSync.exe check-config
MivbSync.exe test-connections
```

`check-config` validates `config.toml` and lists the controllers. `test-connections` checks Neo
(reachable, login, permissions) and reads every MiVB (login, the read, counts per filter).

To see exactly what is read from one MiVB:

```
MivbSync.exe read-mivb --controller MIVB-LON01
```

This lists every number with its name, device type, service type, primary node and what the
sync would do with it ("record", "filtered (ignore_5020)", "skipped (voicemail or RAD port)",
...). Add `--json PATH` to save it. The output holds names and numbers: treat it as personal
data.

These commands run as you, with the passwords stored for you. **Dry run** in the setup window
(or `MivbSync.exe sync --dry-run --no-notify`) previews a sync: it reads every MiVB and ASC Neo,
writes nothing and lists what it would do. To test the real nightly run (as SYSTEM), click
**Run now** in the setup window (or run `MivbSync.exe task run`), then read the newest report.

## The nightly task

The tool manages its own Task Scheduler task, `MivbSync`. Use the setup window's Scheduled task
panel, or these commands from an elevated prompt:

```
MivbSync.exe task install [--time HH:MM]   # create or replace the task (default 02:00)
MivbSync.exe task status                   # installed / enabled / next run / last result
MivbSync.exe task run                      # start a run now
MivbSync.exe task enable | disable         # resume or pause the nightly run
MivbSync.exe task remove                   # delete the task
```

- The task runs daily as SYSTEM, from the install folder, and is stopped after 2 hours. A run
  missed while the machine was off starts when it is back on.
- **After changing a password**: enter it in the setup window and Save while running as
  administrator, or run `set-credential neo` / `set-credential mivb --host HOST` and then
  `task install`. SYSTEM has its own credential store, and this copies the new password into it.
- **After moving** the exe or `config.toml`: run `task install` again. The task stores absolute
  paths.

## First runs (pilot)

1. **Check the read.** Run `read-mivb` for each controller and compare it with what ESM shows:
   people's numbers "record", 5020 IP sets and "Restricted IP Device Only" numbers filtered,
   voicemail and RAD ports skipped.
2. **One to two weeks of dry runs.** Set `dry_run = true` at the top of `config.toml`. Each
   night's report then lists what it **would** create and what it flags, without changing Neo.
   Check that against what you know about the estate.
3. **First live run, by hand.** The first live run usually creates many monitor points at once,
   which the safety cap would hold back. Run it once by hand with
   `MivbSync.exe sync --allow-large-change`, then review the report and Neo.
4. **Go live.** Set `dry_run = false`. The nightly task needs no change.

## Reading the results

Everything is written under `data_dir` (default `C:\ProgramData\MivbSync`):

```
reports\sync-<run id>.txt / .html / .json   one report per run (start here)
logs\sync-<run id>.log                      detailed log per run
runs\<run id>\mivb\<controller>.json        the numbers read from each MiVB in that run
audit\audit-YYYY-MM.jsonl                   every monitor point written or deleted in Neo
state.json                                  what the tool remembers between runs
known_hosts                                 the MiVB SSH host keys
```

About 30 days of history is kept, and older files are removed automatically.

The report shows an overall status (OK, WARN, ERROR or FATAL), then for each controller the MiVB
it read, how old its nightly save was, whether the read was trusted, and the list of actions:
added, flagged, failed, or "would" (dry run or over a safety limit).

**Exit codes.** These are shown in Task Scheduler's "Last Run Result" (in hex). They are bit
flags, so values add up: 0x9 = fatal + warnings.

| Code | Meaning |
|------|---------|
| 0x0 | OK |
| 0x1 | Completed with warnings (flags, a skipped controller, capped changes) |
| 0x2 | An action failed, or the state could not be saved |
| 0x4 | A notification could not be sent |
| 0x8 | Fatal: the run could not proceed (config, credentials, Neo unreachable, another run active) |

Anything other than 0x0 or 0x1 deserves a look at the newest report. `MivbSync.exe task status`
and the setup window decode the code for you.

## Updates

Installed copies update themselves. At the start of each nightly run, the tool checks this
repository. If there is a newer stable release, it:

1. downloads `MivbSync.exe` next to the current one and checks it against the release's
   `SHA256SUMS.txt`;
2. starts the new exe once as a self-test (`--version`);
3. replaces the current exe, keeping the previous one as `MivbSync.exe.old`;
4. runs that night's sync with the new version. The report says "updated A -> B".

Your `config.toml` is never changed by an update. If anything goes wrong (no connection,
checksum mismatch, failed self-test), the current version stays in place and the sync runs as
normal. The report then shows a warning, or just a note if GitHub could not be reached.

- **From the setup window:** when a newer version is available, a bar at the top of the
  window offers **Update now**. It installs the update and reopens the window on the new
  version (Save your changes first).
- **Check by hand:** `MivbSync.exe update --check`. Update now: `MivbSync.exe update`, from an
  elevated prompt when the exe is under `C:\Program Files`.
- **Stay on a version, or roll back:** set `pin = "0.4.0"` under `[update]` in `config.toml`.
  The next run installs exactly that version.
- **Turn updates off:** set `enabled = false` under `[update]`.
- **Roll back by hand:** rename `MivbSync.exe.old` back to `MivbSync.exe`.
- **Network:** outbound HTTPS to `api.github.com`, `github.com`, `objects.githubusercontent.com`
  and `release-assets.githubusercontent.com`. If security software blocks executable
  downloads, allow-list those hosts or turn updates off.
- **Setup window:** close it before the nightly run. A window left open while the exe is
  replaced may fail on its next action; just reopen it.

## Configuration reference

`config.toml` is plain text with comments; the downloaded `config.example.toml` documents every
key. After editing, run `MivbSync.exe check-config`.

| Section | Main settings |
|---------|---------------|
| top level | `customer`, `data_dir`, `dry_run` |
| `[neo]` | `server`, `username`, `verify_tls` (false for a self-signed certificate), `timeout_seconds`, `page_size` |
| `[[controllers]]` | one block per primary controller: `name`, `host`, `integration`, optional `element_id` and `host_key_fingerprint` |
| `[mivb]` | `username` (root), `port` (22), `timeout_seconds`, `command_timeout_seconds`, `extension_regex` |
| `[recording]` | which numbers get a monitor point (see below), `reassign_mode` |
| `[safety]` | `max_file_age_hours` (26: the oldest acceptable nightly save), `max_count_drop_percent` (10), `max_creates_per_run` (100), `max_removals_per_run` (10) |
| `[report]` | `subject_prefix`, `retention_days` (30) |
| `[update]` | `enabled` (true), `pin`, `repository`, `timeout_seconds` |
| `[notify]` | optional Asana / Notion notifications, off by default |

Older configs with `[ftp]`, `[export]` or `[cleanup]` still load; those sections are ignored
with a warning, and Save in the setup window removes them.

**Which numbers get a monitor point.** Every phone number on the MiVB is a candidate, then these
rules apply:

| Numbers | Default | Setting |
|---------|---------|---------|
| Voicemail ports and members of RAD / voicemail hunt groups | skipped | always (never a person) |
| 5020 IP sets (IVR, voicemail and RAD ports) | skipped | `ignore_5020` |
| "Restricted IP Device Only" numbers | skipped | `ignore_device_only` |
| Numbers with device type `No Device` (unassigned) | skipped | `ignore_device_types` |
| Hot-desk users (device type `No Device`) | included | `keep_hot_desk_users` |
| ACD agent IDs (device type `No Device`) | included | `keep_acd_agents` |
| ACD agents | included | `include_acd_agents` |
| Hot desk base sets numbered with a `#` (e.g. `4#1000`) | included | `ignore_extension_regex = '^.*#.*$'` skips them |
| Multi-Device User Group member devices (e.g. `3*001`) | included | `ignore_extension_regex = '^.*\*.*$'` skips them |
| Specific numbers | - | `ignore_extensions = ["2000", "2001"]` |

Local-only DNs are not detected over SSH and are included.

**Extension moved to another integration** (`reassign_mode`):

| Mode | What happens |
|------|--------------|
| `add_only` (default) | Creates the monitor point under the new integration and flags the old one |
| `flag` | Only flags it |
| `move` | Creates it under the new integration, then deletes the old monitor point |

**Safety limits.** A MiVB that cannot be read, a nightly save older than `max_file_age_hours`,
or more than `max_count_drop_percent` fewer numbers than last time is not trusted: that
controller is skipped and reported. If a drop is genuine (a site closed), accept it once with
`MivbSync.exe sync --accept-count-drop <controller>`. A run that would create more than
`max_creates_per_run` monitor points creates that many and reports the rest as "would". Allow
them once with `--allow-large-change`.

**Element ids (clusters).** A single MiVB needs nothing here. In a cluster every MiVB lists every
number of the cluster, but holds device records only for its own sets, so set `element_id` on
every controller to its own primary node: Connect and `read-mivb` suggest the value (the node
holding that MiVB's device records). Each number is then taken only from its home controller's
read. Numbers homed on elements you have not configured are not provisioned (one report note).

## Command reference

| Command | What it does |
|---------|--------------|
| `MivbSync.exe` or `MivbSync.exe setup` | Opens the setup window (`--no-gui` for console prompts) |
| `MivbSync.exe sync` | Runs a sync now (what the nightly task does). Options: `--dry-run`, `--allow-large-change`, `--accept-count-drop CTRL`, `--no-update`, `--no-notify` |
| `MivbSync.exe check-config` | Validates `config.toml` |
| `MivbSync.exe test-connections` | Tests Neo, every MiVB and (if enabled) notifications |
| `MivbSync.exe read-mivb --controller NAME [--json PATH]` | Reads one MiVB and lists every number and what the sync would do with it |
| `MivbSync.exe show-state` | Shows what the tool remembers per controller |
| `MivbSync.exe set-credential neo` / `set-credential mivb --host HOST` | Stores a password in Windows Credential Manager for the current user |
| `MivbSync.exe task install\|status\|run\|enable\|disable\|remove` | Manages the nightly task (elevated prompt) |
| `MivbSync.exe update [--check]` | Checks for, or installs, a newer release |
| `MivbSync.exe probe-neo` | Read-only diagnostics of the Neo monitor point API |
| `MivbSync.exe --version` | Prints the version |

Add `--config PATH` before the command to use a config file other than the one beside the exe.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| `test-connections`: `[FAIL] login` | Wrong Neo username or password | Check `[neo] username`; enter the password again in the setup window (or `set-credential neo`) |
| `[OK] login` but `[FAIL] grants` | The Neo account may not use the MonitorPoint methods | Use a System Provider superuser; enable the Web Service master switch and the MonitorPoint methods on the System tenant |
| `PERMISSION_FUNCTION_NOT_ALLOWED` | One Web Service method is not granted | Grant that MonitorPoint method on the System tenant's Web Service tab |
| "No '...' credential stored" in the nightly run | The password was never copied to SYSTEM | Save in the setup window (as administrator), or `task install` again |
| "Access is denied" / "Not running as administrator" | Changing the task needs elevation | Right-click > Run as administrator, or accept the UAC prompt |
| Last Run Result 0x80070002 | The exe or config moved | `task install` again from the new location |
| MIVB_ERROR "couldn't connect to HOST:22" | No route, a firewall, or SSH off on the MSL | Check port 22 from the sync host to the controller |
| MIVB_ERROR "refused the root password" | Wrong or changed root password | Enter it again in the setup window (or `set-credential mivb --host HOST`), then `task install` |
| MIVB_ERROR "the host key ... is not known yet" | The nightly task never accepts a new host key | Connect the controller once in the setup window (or `test-connections`) |
| MIVB_ERROR "host key has changed" | The MiVB was rebuilt, or this is a different host | Confirm the new key with the MiVB administrator, delete that host's line in `data_dir\known_hosts`, then Connect again |
| MIVB_ERROR "... record length this tool hasn't been proven against" | A MiVB release changed a form's layout | Nothing is guessed and nothing changes in Neo; report it with the `read-mivb` output |
| STALE | The MiVB's nightly save is too old | Check the MiVB's nightly database save; nothing is removed meanwhile |
| COUNT_DROP | Far fewer numbers than last time | Check with `read-mivb`; if genuine, `sync --accept-count-drop <controller>` |
| FLAG_MIXED_HOME_ELEMENTS | A MiVB lists numbers homed on several controllers and no `element_id` is set, or a controller's `element_id` is wrong | Set `element_id` on every controller to the value Connect / `read-mivb` suggests |
| Hot-desk users or ACD agents missing in Neo | Skipped by the filters | See "Which numbers get a monitor point" |
| Report warning "update to X failed" | Download blocked, or the self-test failed | See [Updates](#updates); the current version keeps running |
