# chickenputty/t3code fork

**Retired 2026-12-12.** Adam's PC now runs upstream's nightly builds ("T3 Code (Nightly)", from
pingdotgg/t3code releases, several a day), which update themselves through T3's own Update button
and Settings → About → Update track. The GameFab runner job `adam/t3-fork-sync` is disabled and
nothing here publishes any more. `fork.ps1 restart` / `install -Version <x>-nightly.<date>.<n>`
still work for a timed restart or a rollback to a specific nightly. The text below is the fork as
it was.

This fork is upstream [pingdotgg/t3code](https://github.com/pingdotgg/t3code) `main` plus Adam's
patches. A daily task on Adam's PC merges upstream into the fork, builds the Windows app and
publishes it as a release here. The installed app updates itself from those releases, so upstream
changes and the patches arrive together.

## Branches

| Ref                    | What it is                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `upstream/main`        | pingdotgg/t3code, untouched.                                                                                      |
| `main`                 | The fork: upstream plus the patches. Commit patches here. The sync only ever fast-forwards it.                    |
| `archive/2026-03-fork` | The March 2026 fork (Claude and Gemini adapters, PWA, thread tools) on the old bun toolchain, kept for reference. |

Upstream arrives by merge, never rebase, so `main` is never rewritten and nothing is force-pushed.
A conflict is resolved once and stays resolved.

## Make a patch

1. Edit in `C:\Users\Adam\Workspaces\Misc\t3code` (or a worktree branched from `main`).
2. Commit to `main` and push. Keep each patch a focused commit with a clear subject; the release
   notes list them.
3. Run `pwsh fork/fork.ps1 sync` to build and publish now, or leave it for the daily run.
4. T3 Code downloads the new build by itself (see "Getting a new build into T3") and installs it
   the next time T3 quits.

Try a change without publishing: `vp run dev:desktop` runs the app from source against
`~/.t3/dev`, never the live `~/.t3/userdata`. `pwsh fork/fork.ps1 sync -NoPublish` builds the
installer only.

Put fork-only files under `fork/`. Upstream never touches that folder, so it never conflicts.

## What the sync does

`pwsh fork/fork.ps1 sync` (the task "T3 Code fork sync", daily 05:17, catches up after a missed run):

1. Fetches `upstream/main` and `origin`.
2. Stops if nothing changed since the last published build.
3. In its own worktree (`%LOCALAPPDATA%\t3code-fork\build`), merges upstream into `main`.
   On a conflict it stops, leaves `main` alone and shows a Windows notification.
4. Installs dependencies, typechecks when a patch touches app code, builds the resource
   monitor with its own Rust (`%LOCALAPPDATA%\t3code-fork\rustup`, latest stable, apart from the
   system Rust) and builds the NSIS installer.
5. Pushes the result to `origin/main`, publishes release `v<version>` here (draft first, public
   once every file is up) and fast-forwards `main` in the checkout. If the checkout has local
   edits that the update would overwrite, git refuses and the status says so.
6. Keeps the last 5 releases and the last 3 local builds.

Versions look like `0.0.43-fork.20260929.1`: the next patch after upstream's package version, the
date and a counter, the same shape as upstream nightlies. The app compares versions, so each build
reads as newer. Only `-nightly` and `-preview` versions change the app's name and icon, so the fork
keeps "T3 Code (Alpha)" and its data folders.

The build bakes in the same public T3 Connect settings as official builds (Clerk key, JWT
template, CLI OAuth client, relay URL) so sign-in, the relay and mobile pairing keep working. It
leaves out T3's own tracing token and the WSL runtime (projects inside WSL are not supported by
fork builds).

## Commands

```powershell
pwsh fork/fork.ps1 status          # checkout, patches, last build, installed build, update, what is armed
pwsh fork/fork.ps1 patches         # the fork patches on top of upstream, with a diffstat
pwsh fork/fork.ps1 sync            # merge upstream, build, publish (what the task runs)
pwsh fork/fork.ps1 sync -NoPublish # build the installer only
pwsh fork/fork.ps1 sync -Force     # rebuild and republish even if nothing changed
pwsh fork/fork.ps1 merge           # merge upstream into main in the checkout, to resolve by hand
pwsh fork/fork.ps1 restart         # quit T3 once this thread's turn ends, install, reopen, report
pwsh fork/fork.ps1 restart -WhenIdle            # the same, once no agent has worked for 10 minutes
pwsh fork/fork.ps1 restart -WhenIdle -Probe     # what it would do and what is busy, without doing it
pwsh fork/fork.ps1 restart -Cancel
pwsh fork/fork.ps1 restart -WhenIdle -Compact    # also shrink the database while T3 is closed
pwsh fork/fork.ps1 install         # install the newest fork build when T3 Code quits (switching over)
pwsh fork/fork.ps1 install -Version 0.0.43-fork.20260929.1   # roll back to an older build
pwsh fork/fork.ps1 task install    # (re)register the daily task; task run starts it now
pwsh fork/test-restart.ps1         # tests the install and restart logic on a windowless stand-in app
```

Logs, state and builds live in `%LOCALAPPDATA%\t3code-fork` (`logs\`, `state.json`, `release\`,
`restart.json` while a restart is armed, `config.json`).

## When the sync reports a conflict

Upstream changed code that a patch also changes. In the checkout, on a clean `main`:

```powershell
pwsh fork/fork.ps1 merge   # merges upstream/main and lists the conflicts
# resolve, keeping what the patch is for on top of the new upstream code
git add <files>; git commit --no-edit
vp i; vp run --filter <package> typecheck
pwsh fork/fork.ps1 sync
```

If upstream now does what a patch did, drop the patch side in the resolution.

## Getting a new build into T3

Fork builds from `0.0.45-fork.20260929.4` on update themselves (patch `8f9acc360f`): T3 checks
15 seconds after it starts and every 4 minutes, downloads a new build in the background, and
when T3 quits it runs that installer silently and reopens on the new build. Its own **Update**
button still installs at once. So normally nothing needs doing: quit T3 when convenient.

For a restart at a chosen moment, use `restart`, not `install`:

- `pwsh fork/fork.ps1 restart` quits T3 as soon as the calling thread's turn ends (so its reply
  is saved), installs the newest fork build, reopens T3, checks the installed build and sends the
  result to that thread. From a plain terminal it restarts in a few seconds and only shows a
  notification.
- `pwsh fork/fork.ps1 restart -WhenIdle` waits until no thread is mid-turn and no agent tool has
  run for 10 minutes (background jobs of idle threads count as work; MCP servers, npx and bare
  shells do not), shows a notification, looks once more a minute later, then does the same.
  `-Ignore <regex>` (or `idleIgnore` in `config.json`) names background processes that should
  not hold it up; `-GiveUpAt <time>` (default 12 hours; 30 minutes without `-WhenIdle`) ends the
  wait with a message to the thread. `-Thread <id>` reports to another thread. `-Probe` shows
  what is busy and what it would do. `-Force` restarts even when T3 already runs the newest build.

Every restart snapshots the database first and runs as the one-shot task "T3 Code fork restart"
(through `wscript`, so no console window flashes), because anything started from a T3 terminal
dies with T3. It replaces a waiting `install` task, so only one of them is ever armed. Log:
`%LOCALAPPDATA%\t3code-fork\logs\restart-*.log`. Thread states and messages go through
agent-kit's `t3` CLI (`config.json` `t3Cli`, or `T3_CLI`, else
`%USERPROFILE%\Workspaces\Centio\agent-kit\bin\t3.mjs`); `-WhenIdle` needs it.

### Never two installers

When T3 quits with a downloaded update, it starts its own installer, and a waiting `install` or
`restart` would start a second one. Both now watch for T3's installer (it runs from the updater's
cache, `%LOCALAPPDATA%\t3code-updater`) in the 5 seconds after T3 quits. If it runs, they wait
for it to finish and install their build on top only if T3 installed something older (or the
build asked for is an older one, a rollback). A rollback lasts until T3's next quit, when it
installs the newest build again; set `T3CODE_DISABLE_AUTO_UPDATE=1` for T3 to stay on it.

### Why the wait watches the main process

The install waiter used to look for "no T3 process" every 5 seconds. On 2026-09-30 T3 quit and
was reopened 2 seconds later, so the waiter never saw a moment without T3 and skipped the
install. It now blocks on the handle of T3's main process (the `T3 Code (Alpha).exe` without
`--type=` whose parent is not T3), so a quit is always seen. A T3 reopened before the install is
closed again, and a T3 opened while the installer runs is restarted afterwards on the new files.

## Switching the installed app to the fork, and back

The official app updates from pingdotgg. `pwsh fork/fork.ps1 install` switches it once:

1. Snapshots the live T3 database (`~/.t3/userdata/statev2.sqlite`, read-only `VACUUM INTO`) to
   `%LOCALAPPDATA%\t3code-fork\backups` (only the newest snapshot is kept).
2. Waits for T3 Code to quit (the one-shot task "T3 Code fork install", so it survives T3
   closing), installs silently and reopens T3 Code. Every running agent session ends when T3
   Code quits.

After that the app updates from this fork's releases like any other update. `install` is also
the way to roll back (`-Version`); for a newer build, `restart` does the same and more.

## Keeping T3 light

- **Database.** The server prunes superseded events from `statev2.sqlite` every 6 hours
  (`DatabaseStorage`), but the file only shrinks after one VACUUM turns on incremental
  auto-vacuum. `restart -Compact` runs the build's `doctor --fix` while T3 is closed to do that.
  On 2026-10-29 a trial on a copy of the 30.8 GB database found little to gain (about 3 GB): the
  space is live turn history. The VACUUM needs about 2.5x the database size free on C:, on top of
  the snapshot every restart takes into `%LOCALAPPDATA%\t3code-fork\backups`.
- **Checkpoints.** Set `T3CODE_CHECKPOINT_SKIP` (user environment, `;`-separated folders) to stop
  T3 checkpointing threads under those folders; each checkpoint runs `git add -A` over the whole
  checkout. T3 reads it at start, so restart T3 after changing it.
- **Patches** (in app code, marked `Fork:`): sidebar rows subscribe to git status as background
  and refresh every 5 minutes instead of 30 s (`VcsStatusBroadcaster`); the PR discovery sweep runs
  every 5 minutes instead of every minute (`ThreadPullRequestService`); PR lists in the thread
  details and the linked-PR panel mount 10 rows at a time with "Show more".

## Testing the install and restart logic

`pwsh fork/test-restart.ps1` runs the waiter and the restart runner against a stand-in app in a
temp folder, never the real T3: the quit-and-reopen race, T3's own installer at quit, T3 opened
during the install, T3 not running, and a restart with and without an install. Everything it
starts is windowless (a stub started with `CreateNoWindow` that "closes" through a file), and a
watcher fails the run and stops every test process if any of them owns a visible window or the
keyboard focus. `-ProveOnly` runs just that check with one stand-in. It runs on Adam's desktop,
so keep it that way: no console installers, no windowed stand-ins, no `pwsh -WindowStyle Hidden`.

Fork builds track upstream `main`, which is ahead of the latest stable release, so the app
migrates the database forward the way a nightly does. To go back to the official app, install the
latest official release from pingdotgg/t3code; if it cannot read the newer database, restore the
snapshot from `backups` while T3 Code is closed.

Rolling back behind the explorer sidebar (agent/explorer-sidebar, 2026-10-11) costs saved views.
Builds from it store a view with the `threads` layout (the built-in Threads view, and its copies)
in `savedViews`. An older build cannot read that layout, so it sees no saved views at all, and its
first view edit writes its own list over them. Copy `savedViews` out of the server's
`settings.json` before rolling back if you want them back later.

## Setup on a new machine

1. `irm https://vite.plus/ps1 | iex`, then move its two `vite-plus` PATH entries to the end of the
   user PATH (its shims would otherwise shadow the system `bun`, `pnpm` and `yarn`). Inside this
   repo `vp` runs Node 24 from `engines.node`.
2. Rust via rustup (the sync installs its own stable into its state folder), Python 3, Visual
   Studio 2022 with C++ build tools. The Spectre libraries upstream lists are not needed: the sync
   builds the resource monitor itself and passes `T3CODE_DESKTOP_REUSE_RESOURCE_MONITOR=1`.
3. `git remote add upstream git@github.com:pingdotgg/t3code.git`, `vp i`, then
   `pwsh fork/fork.ps1 task install`.

GitHub Actions are disabled on this fork: upstream's workflows need their Blacksmith runners, and
the build runs on Adam's PC instead.
