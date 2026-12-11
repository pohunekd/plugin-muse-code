# plugin-muse-code

Pohunek runtime plugin for [Meta's Muse Code](https://dev.meta.ai/docs/muse-code)
terminal coding agent.

| | |
|---|---|
| Repository | `pohunekd/plugin-muse-code` |
| Package id | `pohunek.runtime.muse` |
| Runtime id (`--agent`) | `muse` |
| Upstream | Meta Muse Code (proprietary CLI; the SDK and wire schema are MIT) |
| Status | **0.2.1 released and admitted to the official plugin index** (entry `official/pohunek.runtime.muse/0.2.1.toml` in `pohunekd/pohunek-plugin-index`, since `index-1796984750`; 0.1.0 since `index-1795175178`). Version 0.1.0 was installed by id on Linux x86_64 and macOS arm64 with core v0.43.1 ([issue #5 comment](https://github.com/pohunekd/plugin-muse-code/issues/5#issuecomment-7038915694), admission run in [pohunek-plugin-index#10](https://github.com/pohunekd/pohunek-plugin-index/pull/10)); that record is not committed under `compat/`. Installing 0.2.0 by id is `unverified` (see the platform tables under "Verified behaviour"). The package covers launch, program status, session identity, resume and subagents; transcript attribution is unverified end to end; no fork. The package is proven against Muse Code 1.4.14 (`compat/RELEASE`) and core `e346eb76c`, v0.43.1 (see `kit/Cargo.toml`; the `kit` tests run against it, the `scripts/smoke` rows below ran with the v0.43.1 release binaries in a qemu/KVM guest) |

The plugin carries data and evidence only (descriptor, detect rules, captures).
The checkout holds package 0.2.1, which widens the supported range to
`[1.4.14, 2.0.0)`; 0.2.1 is released ([v0.2.1](https://github.com/pohunekd/plugin-muse-code/releases/tag/v0.2.1)) and admitted to the official plugin index, so an install by id resolves 0.2.1.
It needs a core with every runtime feature its descriptor lists in `requires`
(`package/runtime.toml`); core 0.39.0 has all of them.
Handlers, reporters and parsers stay in the core repository
[`zajca/pohunek`](https://github.com/zajca/pohunek); the plan is the epic
`zajca/pohunek#1644` and the issues P0-P5 of this repository.

## What is here

| Path | Content |
|---|---|
| `package/runtime.toml`, `package/detect.toml` | The runtime package: descriptor and detection manifest, exactly what the archive holds |
| `kit/` | Stand-in for the plugin kit: a test crate that builds the package twice, installs it through core's definition path, reads the version banner and the process forms, and runs the detection manifest on every file of `compat/screens` and on the titles of `compat/osc7501` |
| `scripts/smoke` | End-to-end check against a pohunek build and an installed Muse: isolated daemon in a loopback-only namespace, launch, input, status, update |
| `scripts/capture` | Capture kit (bash, no third-party code): installs Muse into a throwaway HOME, drives it in a terminal and records what it shows |
| `scripts/hook-log` | Hook command that logs the stdin payload and the environment names of a hook call |
| `scripts/model-stub` | Loopback model endpoint (bash + jq) for approval and question screens without a model |
| `scripts/real-run` | Runner of the manual run with a real Meta model (#28): isolated daemon root, counting hooks, per-scenario step and wall caps, a spend stop line, aborts on an unexpected tool, evidence redaction and the scan that gates it |
| `compat/RELEASE` | The Muse release every capture comes from |
| `compat/install/` | `--version`, install layout, binary sha256, the process the launcher leaves running |
| `compat/help/` | `--help` of every command |
| `compat/screens/<scenario>/<width>.txt` | Terminal screens at widths 20 to 200: trust, login, api-key, idle, working, done, approval, question, update-notice, clear, fork, resume, seed |
| `compat/osc7501/` | OSC 7501 program-status records per scenario, terminal titles, the startup queries |
| `compat/hooks/<scenario>/` | One JSON file per hook call: event, stdin payload, environment names, the `MUSE_*`/`TBH_*` values |
| `compat/real/linux/` | Evidence of the real-model run per scenario: activity samples, screens, hook calls (long strings shortened), `ps` arguments, the runner's result; ids, paths and handshake values replaced by placeholders |
| `compat/macos-arm64/` | The same layout for macOS arm64: install, help, the login, api-key, trust, idle, working, done and update-notice screens, OSC 7501 records and titles, the default-HOME tree and the credential backend the sessions report |
| `compat/sessions/` | Session store tree and the first records of a session (strings over 80 characters become `<N chars>`; host fields such as pids and free disk space are dropped) |

## No credentials, no real model in automation

CI, the capture kit and `scripts/smoke` never log in, never store a credential
and never call a real model:

- Model-free turns use Muse's own `--provider echo`.
- Every step except `install` runs in a network namespace that has only a
  loopback interface, so no capture can reach Meta.
- Approval and question screens use `scripts/model-stub`, a loopback endpoint
  reached through `--base-url`. The CLI gets a placeholder `META_API_KEY` for
  that run only; the kit fails if any credential file appears.
- The browser sign-in entry of the login screen is never selected: Enter on it
  starts a device-code request at Meta.

A real Meta model runs only in the manual verification run of #28: through an
isolated Pohunek daemon root, in a throwaway repository with synthetic content,
within a budget the owner sets. It never runs in CI, in the capture kit or in
`scripts/smoke`. That run, too, never logs in to Meta through the browser
sign-in and never stores or prints a credential.

`scripts/real-run` drives that run. `setup` writes the agent profile without
a key (`profile` writes it again for a rerun after the profile was removed);
the operator adds `META_API_KEY` to its `[env]` and the runner never reads it, except inside `scan-profile`, which uses the value as the needle of
the evidence scan without printing it. The isolated daemon names an overlay
whose CLI the host lacks in its `overlays.toml`, so it serves its local socket
only. `scripts/real-run --help` lists the commands; a dry run against
`scripts/model-stub` (`setup --stub-port`) exercises every step without a
model.

## Running the kit

Needs bash 4+, tmux, curl, jq, sed, awk, perl, sha256sum, git, ps, socat, ip, mount,
hostname and util-linux `unshare` 2.38+ with unprivileged user, network, mount
and UTS namespaces (`--map-root-user`, `--map-user`). `CAPTURE_VM=1` also needs
`systemd-detect-virt`.

```bash
scripts/capture --root /path/to/scratch --dry-run all   # plan and tool check; no network
scripts/capture --root /path/to/scratch all             # install Muse there and capture everything
scripts/capture --root /path/to/scratch hooks stub      # single steps
```

`--root` receives the throwaway HOME (the CLI is installed into
`<root>/fakehome/.local/bin`), one XDG root per scenario and the raw terminal
streams. Run it on a disposable host or VM; never point it at a real HOME.
Paths below `--root` are replaced in the evidence by a placeholder of the same
width, so the layout of narrow screens is preserved.

On macOS the kit runs the screen and OSC steps (`install version login trust turn update-notice`; `hooks`, `sessions` and `stub` are refused) under a `sandbox-exec` profile, with bash 4+ and GNU sed, stat, find and date first on the PATH (for example from nix); `--out compat/macos-arm64` selects the evidence directory. The profile denies all socket traffic including loopback, allows unix sockets only below `--root` (tmux, at most 60 characters), denies the mach lookups that resolve names, reach the Security server or hand a URL to the user's browser, denies the real user's Keychain files, and denies `/usr/bin/open`. The browser hand-off (LaunchServices, `nsurlsessiond`) and `/usr/bin/open` denies are not probed. The credential backend is forced to a file for every launcher; the sessions report it in `compat/macos-arm64/sessions/credential-backend-*.txt`, and the kit fails if a session reports another backend. Before the first step the kit takes controls outside the sandbox (a name resolves, a loopback connection works, an item in a throwaway keychain under the root can be read) and requires each probe to fail inside it; the resolver socket is probed inside only. The sessions that ran under these denies report the file backend, which shows which backend was selected; it does not show that the CLI made no Security framework call. Its scan also looks for the host name, computer name, full name, serial number and hardware UUID, which it reads at run time.

The profile does not confine the filesystem: the CLI can still read the real user's home and write below its `~/Library`, so a dedicated throwaway user or a VM would be stronger. The default-HOME tree on macOS lacks the `runtime/` and `session-server` entries of the Linux run.

On Linux, `CAPTURE_VM=1` runs the steps without namespaces inside a KVM or QEMU
guest that has no network interface (a `-nic none` VM), as a normal user with
`--root /run/capture-root`; the kit refuses it anywhere else, containers
included (`systemd-detect-virt --container` must print `none`). The steps a VM
run supports are `login trust turn update-notice hooks sessions stub`; `install`
and `version` are refused, because they need the installer download. The evidence of
the `turn`, `sessions` and `stub` steps, the idle, resume and seed screens
among it, comes from such a run.

To recapture in a VM (the run behind `turn`, `sessions` and `stub` used the
Debian 13 `genericcloud` image `20261103-2651`, checked against its
`SHA512SUMS`, on KVM with 2 vCPUs and 4 GiB):

- Boot the image once with a network device and only install the tools
  (tmux, jq, socat, perl, git, curl, iproute2, procps, util-linux,
  bubblewrap) and add a normal user whose home is
  `/run/capture-root/fakehome`; no Muse, repository or key is in the guest yet.
- Boot it again with `-nic none` and hand in a plain tar of the repository and
  the four install files of `compat/install/layout.txt` on a read-only disk.
  Bind a directory on the guest disk onto `/run/capture-root` (the guest's
  `/run` tmpfs is smaller than the binary) and copy the install files to
  `/run/capture-root/fakehome/.local/bin`.
- As that user, with a UTF-8 locale, run
  `CAPTURE_VM=1 scripts/capture --root /run/capture-root turn sessions stub`,
  write `compat/` to a second disk, and copy each `step_owned` path over the
  repository's.

A new Muse release is captured by re-running the kit when `min` moves and when
the next major arrives: the range `[min, below)` runs to the next major, so a
later minor of the verified line is supported without new captures.

## Install and use

```bash
pohunek plugin install pohunek.runtime.muse
```

The install is a two-step review: the command above runs a dry run and prints
what the package declares together with the resolved `<package-id>@<version>`;
repeat the printed command with `--yes` to install it from the official plugin
index (version 0.2.0 needs core >= 0.41.0, tested with v0.43.1).

The plugin is admitted in the official plugin index: version 0.1.0 since
`index-1795175178` (it launches every session with `--trust-workspace`) and
version 0.2.0 since `index-1795199465`. To install from a checkout instead:

```bash
cargo xtask package build /path/to/plugin-muse-code/package --output muse.tar.zst   # in zajca/pohunek
pohunek plugin install ./muse.tar.zst --sha256 sha256:<digest> --yes
pohunek plugin enable pohunek.runtime.muse
pohunek plugin select pohunek.runtime.muse
pohunek session new --agent muse
```

or, for development, `pohunek plugin link package --yes` followed by `enable` and
`select`. Muse itself is installed by its own installer
(`curl -fsSL https://dev.meta.ai/install.sh | sh`) and must be on the daemon's
`PATH`; sign in once (`muse`), or set an API key, before a session can do
work.

What the package does:

- Launches `muse` with `MUSE_NO_AUTO_UPDATE=1`. In version 0.2.0 `--trust-workspace`
  is not a launch argument: the descriptor declares it as `trusted_checkout_args`
  and core appends it (also on resume) to a session or profile that resolves
  0.2.0, only for the operator's own checkout, where core
  proves over https from GitHub that the project's `origin_url` is a public
  repository listed in `[checkout_trust] trusted_repositories` of `service.toml`
  and that every declared path equals the tree of the remote `HEAD`
  (`checkout-trust-args-v1`; core >= 0.41.0: v0.40.x refuses the descriptor
  because it has no `[fork]` table). The declared
  paths are `.agents`, `.claude`, `.codex`, `.muse`, `AGENTS.md` and
  `CLAUDE.md`: an ad-hoc probe of Muse 1.4.14 (loopback only, echo provider; not
  a kit capture) loaded project skills from `.agents/skills`, `.claude/skills`
  and `.codex/skills` and named `AGENTS.md` and `CLAUDE.md` as rules files, and
  the hook captures use `.muse/hooks.json`. That list is what the probe saw;
  that no other path loads (project plugin config, nested rules files) is
  unverified. A path that does not exist passes the check. A trusted workspace loads
  project hooks, rules and skills, and project hooks run outside Muse's sandbox.
  Any other checkout (a fork or foreign-PR head, an unlisted or private
  repository, a dirty declared path, no route to GitHub) gets no flag and shows
  Muse's trust dialog.
- Refuses `session input` with `session_input_blocked` while any dialog shows
  (trust, sign-in, API key, approval, question): Muse takes Enter as the choice
  of the preselected entry, so text sent while the trust dialog shows would
  trust the workspace unseen. Text sent while the approval dialog shows would
  allow a command unseen, and text sent while the question picker shows would
  pick an answer unseen; both are unverified.
- Accepts the release range `[1.4.14, 2.0.0)`, read from
  `Muse Code <release> (<release>-R<n>.<m>)`; the leading release is compared.
  The range runs to the next major, so a later `1.x` minor is accepted without
  a new capture and `2.0.0` is refused.
- Reports `idle`, `working` and `blocked` from the screen (composer, status
  line, trust, sign-in, API-key, approval and question dialogs), from the
  terminal title, and from OSC 7501 records (`app=muse`, the probe is answered).
- Reads Muse's session logs below `$XDG_DATA_HOME/muse/sessions` (else
  `~/.local/share/muse/sessions`), `YYYY/MM/DD/<uuid>/session.jsonl`, to attribute
  a Muse the user runs outside Pohunek; the kit checks the declared parser and
  root, and no run attributes such a Muse end to end (unverified). Recovery
  refuses a session whose `<uuid>/session.jsonl` is gone
  (`agent_native_reference_missing`).
- Types the first prompt once the composer is drawn (`ready = "screen_idle"`); the prompt is not an argument, so a prompt such as `logout` never selects a subcommand.

Limits:

- Upgrade from 0.1.0: installing 0.2.0 does not remove the 0.1.0 digest, and
  0.1.0 launches every session with `--trust-workspace`. A host profile that
  pins the 0.1.0 `digest` keeps resolving it, so repin every Muse host profile
  to the 0.2.0 digest. A session created under 0.1.0 resumes from its frozen
  0.1.0 definition (core adopts a newer package on resume only for an official
  index install, and a profile session also needs the profile pinned to the
  newer digest) and keeps the flag for any checkout: stop such sessions and
  create them again instead of resuming them. Remove or disable the 0.1.0
  package so nothing resolves its digest. The guarantees below hold for
  sessions and profiles that resolve 0.2.0 (traced in core's source by a
  reviewer, not run).
- Operator step: add `owner/repo` (lower case) to `[checkout_trust]
  trusted_repositories` in the host's `service.toml` for every repository whose
  checkouts Muse may trust. Only public GitHub repositories qualify, and the
  declared paths must match the remote `HEAD` exactly; an untracked or ignored
  file below a declared path withholds the flag. Muse itself writes there:
  its built-in skills name `.agents/plans`, `.agents/memory` and
  `.agents/skill-drafts` (unverified, read from the binary's skill texts), so a
  checkout where Muse has written them loses the flag until they are committed
  or removed, and `.claude` or `.codex` local settings do the same. Core checks
  only the declared paths, not what a hook runs: a `.muse/hooks.json` hook that
  calls a script outside them (for example `./scripts/x.sh`) runs that file
  unchecked, so list only repositories whose hooks, skills and project-scope
  plugin sources (`muse plugins install --scope project <path>`, whose source
  can lie outside the declared paths; unverified) reference nothing outside the
  declared paths. This follows the owner's fail-closed ruling on
  #18, and it also withholds trust from private and unlisted repositories.
- A withheld flag leaves Muse's trust dialog on screen in every root Muse does
  not trust yet; `session new --input` there fails with
  `session_input_not_ready` after the startup grace, and the session is rolled
  back: start it without `--input`, answer the dialog in `pohunek attach`, then
  send input. Muse keeps the answer per workspace root in
  `$XDG_CONFIG_HOME/muse/trust.json`, so a new worktree asks again, and a root
  the operator answered once is trusted by Muse from then on whatever core
  decides.
- On a slow host Muse can need longer than core's initial-input startup grace
  (`input.initial_startup_grace_ms`, 5 s by default) to draw its composer, even
  in a root it trusts: `session new --input` then fails with
  `session_input_not_ready` and the session is rolled back (seen twice in a 2
  vCPU qemu guest). Raise the grace, or start the session without `--input` and
  send the input once the composer shows. `scripts/smoke` creates such a
  session again up to three times; no passing run needed the retry, so that
  path is unverified.
- A host profile that resolves 0.2.0 cannot force `--trust-workspace`: core
  v0.41.0 and later drop a run of the declared flag from descriptor and profile
  `args`. Core v0.40.x refuses this descriptor (it requires a `[fork]` table).
  A profile that adds
  `--yolo` (it also trusts the workspace, and disables approval and the sandbox)
  bypasses the check; do not use it on a checkout you did not verify.
- The positive case (a listed public checkout launches with the flag, Muse then
  skips the dialog) needs github.com, which the loopback-only smoke cannot
  reach: it rests on core's own tests (`crates/daemon/tests/package_methods.rs`,
  `crates/daemon/tests/health_socket/agent_options.rs`) and is unverified with
  Muse end to end.
- Session identity comes from the root thread's `SessionStart` hook, which Muse
  reports with a turn (no capture shows one before the first turn): a session
  stopped before its first turn has no reference, and `session resume` refuses
  it (`native_identity_missing`).
- `/clear` does not move the reference on Muse 1.4.14: Muse runs the new
  session's hooks without the variables passed by `-c managed_hooks_env_vars`,
  so the reporter cannot reach its session, and `session resume` continues the
  conversation from before `/clear` (core issue pending).
- Fork is unsupported: Muse forks only inside its TUI (`/fork`), so the
  descriptor declares no fork.
- Background observer threads (`subagent_id` ending in `-reminder`) are never
  Pohunek subagents. A subagent the model spawns is reported with no role,
  because `SubagentStart` and `SubagentStop` carry none. They carry two ids:
  `subagent_id`, the spawn handle the model passes to `subagent_wait` and the
  subagent `id` in `session list`, and `child_session_id`, the child's session
  (equal to the hook's `session_id`; the child's own hooks run on that thread).
  The model's role shows only in the `PreToolUse` of `subagent_spawn`
  (`tool_input.role`) (real run, scenario 5).
- A Muse started by hand inside a Pohunek shell session is attributed through
  its process (`active_agent_base` `muse`), not through its session log;
  unverified end to end.
- No profile isolation (owner decision Q4): every profile shares Muse's config
  home, data root, trust list and stored sign-in, and profiles differ only by
  `args` and `[env]`. A profile that sets `META_API_KEY` in its `[env]` hands
  Muse that key; Pohunek never writes it into a descriptor, log or session
  record. `pohunek session new` cannot take the key from the caller's
  environment today.
- `Always allow in this workspace` is in the approval rule from prior art and
  is unverified. No rule names the approval profiles (`Ask me`, `Read-only`,
  `Unrestricted`); only `Auto-review` appears in a capture, in a footer no rule
  reads.

## Checks

```bash
(cd kit && cargo test --locked)          # descriptor, version, process, screens, titles
scripts/smoke --root /path/to/scratch \
  --core-bin /path/to/core/target/debug --muse-dir /path/to/muse/install   # the release in `compat/RELEASE`
```

`kit/` pins the core revision it is proven against, v0.43.1 (`kit/Cargo.toml`), and the
Rust toolchain of that revision (`kit/rust-toolchain.toml`). Move both together
with a new core release, after the nightly core has passed the same tests.

## Verified behaviour

Every row comes from a capture of the release in `compat/RELEASE` on Linux
x86_64 in a throwaway HOME. "Stub" means the behaviour was observed against the
loopback model stub, not a real model. Behaviour without a capture is listed as
unverified.

| Area | Result |
|---|---|
| Version line | `muse --version` prints `Muse Code 1.4.14 (1.4.14-R7309.1)`; the release id is `X.Y.Z-R<n>.<m>` |
| Install | Launcher script `muse` plus `.muse-version`, `.muse-release-info.json` and the static binary `muse-bin-<release>`; the pane process is the binary, so `comm` is `muse-bin-<release>` truncated by the kernel |
| Trust dialog | `Do you trust this workspace?` with `1  Trust and continue` / `2  Quit`; `--trust-workspace` skips it and writes no `trust.json` (`scripts/smoke`, earlier descriptor); answering the dialog writes `$XDG_CONFIG_HOME/muse/trust.json` as `{"schema_version":1,"projects":{"<absolute workspace>":{"decision":"trusted"}}}` and leaves the workspace untouched (probe of 1.4.14 in the loopback-only namespace, echo provider; not a kit capture) |
| Login | Two entries, `Log in with browser` and `Set an API key`; the key prompt reads `Paste your Model API key.` |
| Idle | Composer prompt `❯`, footer `<model> · <cwd> · Auto-review`; `⟩` is the cursor of dialogs and pickers, not the idle prompt |
| Working | `◇`/`◈ Thinking (Ns · esc to interrupt)`, also `Calling tools`, `Double checking`, `Request user input <header> — running` (glyph alternates) |
| Approval (stub) | `Would you like to run the following command?` with `Allow this stage once (y)` and `Abort the entire command (esc)` |
| Question picker (stub) | `Enter to select · ↑/↓ to move · Tab for an optional note · Esc to interrupt` |
| OSC 7501 | Sent as `ESC ] 7501 ; ? ESC \` at startup; records follow only after the probe is answered with the same sequence, so the descriptor must answer it; `app=muse`; states `idle`, `working`, `done`, `blocked:kind=permission:app=muse`, `blocked:kind=question:app=muse`, `state=working:app=muse:id=term-<hex>` and `state=clear:id=term-<hex>` for background terminals; terminator `ESC \` |
| Terminal title | `OSC 0`: the workspace directory name when idle, prefixed by a braille spinner frame while working |
| Terminal modes | Bracketed paste, focus reporting and the kitty keyboard protocol are enabled; the CLI queries `OSC 10`, `OSC 11`, `OSC 4;0..15` and the cursor position at startup |
| Hooks | Project `.muse/hooks.json` (needs trust) and a managed file through `TBH_MANAGED_HOOKS_PATH` both run; project hooks were captured with `--trust-workspace` only |
| Hook environment | Cleared to `HOME`, `MUSE_SESSION_ID`, `MUSE_THREAD_ID`, `PATH`, `PWD`, `SHLVL`, `TERM` and, on most calls, `TRACEPARENT`; `-c 'managed_hooks_env_vars=["NAME"]'` adds names, without it they are dropped |
| Hook payload | `transcript_path` is always `null`; fields per event are in `compat/hooks/` |
| Session start hook | `SessionStart` `source` is `startup`, `clear`, `resume` or `fork` |
| Subagents | Background observers report `SubagentStart`/`SubagentStop` with `subagent_id` like `skill-reminder` and their own `session_id`; `MUSE_SESSION_ID` stays the root session |
| Session store | `$XDG_DATA_HOME/muse/sessions/YYYY/MM/DD/<uuid>/session.jsonl`, subagents below `subagent/<uuid>/`; the config home gets no `settings.json` |
| Resume and fork | `muse resume <id>` works for a root session and for a fork; `/fork` prints the fork id and `muse resume <id>`; `/clear` starts a new session and prints the old id |
| Prompt seed | `muse "<prompt>"` submits the prompt as the first turn |
| Model-free modes | `--provider echo` (credential-free) and `--base-url` against a loopback endpoint both work |
| Package (P1) | `kit` tests: reproducible build with only `detect.toml` and `runtime.toml`, daemon accepts the descriptor, banner `Muse Code 1.4.14 (1.4.14-R7309.1)` is in range and 1.4.13, 2.0.0, 2.1.0 and malformed banners are refused while the later minors 1.4.15, 1.5.0 and 1.19.0 are accepted, the captured process matches, 55 screens of 15 scenarios read as the case table says, a spinner title reads working; the macOS `working` screens at 120 and 200 columns (the `◆` status line) read working through `working_status_line`; the launcher update-notice line alone (Linux and macOS captures) reads working through `launcher_update_notice`, while the drawn `update-notice/120.txt` reads idle because `idle_composer` outranks that rule |
| Launch (P1, `scripts/smoke`) | Descriptor 0.2.0 through the pohunek v0.43.1 release binaries, Muse 1.4.14, in a loopback-only namespace inside a `-nic none` qemu/KVM guest (Debian 13, 2 vCPU, 2 GiB): in a checkout that no `[checkout_trust]` list names, no launch carries `--trust-workspace` (also not from a profile that names it), Muse shows its trust dialog, the session reads `blocked`, `session input` is refused with `session_input_blocked` and an initial input with `session_input_not_ready`, and no trust record is written; in a workspace that Muse's own trust record (`trust.json`) trusts, `--agent muse` launches without the flag, shows no dialog, reaches the composer, renders an echo turn, and after stop `session resume` runs `muse-bin-<release> -c managed_hooks_env_vars=[...] resume <id>`; with a profile of `--provider echo` the initial input reaches the composer, `echo: <prompt>` renders, the session reads `working` during the delayed echo and `idle` after it, a second input works; the launcher records no update check and the release files stay unchanged. The positive case (a listed public checkout launches with the flag) is unverified with Muse; the seeded trust record is a probe format, not a kit capture |
| Identity and resume (P2, `scripts/smoke`) | Same run (descriptor 0.2.0, core v0.43.1): with `--provider echo` the first turn binds the session to the Muse session id that names its `<uuid>/session.jsonl` directory, the reminder threads are filtered, and `session resume` runs `muse-bin-<release> <profile args> -c managed_hooks_env_vars=[...] resume <id>` in the workspace, without `--trust-workspace`, with `TBH_MANAGED_HOOKS_PATH` and `POHUNEK_SESSION_ID` in its environment and the reference unchanged |
| Recovery and profile key (P3, `scripts/smoke`) | Descriptor 0.2.0, core v0.43.1, in a `-nic none` qemu/KVM guest, in a workspace trusted through the seeded Muse trust record: With the session log moved away `session resume` is refused with `agent_native_reference_missing`; a profile with `--provider meta --base-url` on the loopback stub and a placeholder `META_API_KEY` in `[env]` runs a turn that renders the stub reply, and the placeholder appears in no file below `--root` except the profile |
| Input on the approval dialog (stub, `scripts/smoke`) | Descriptor 0.2.0, core v0.43.1, in a `-nic none` qemu/KVM guest, in a workspace trusted through the seeded Muse trust record: With the stub's scripted bash call the session reads `blocked` on `Would you like to run the following command?`, `session input` is refused with `session_input_blocked`, the command does not run and the dialog still shows |
| Update opt-out | In the launcher source `MUSE_NO_AUTO_UPDATE=1` skips the only code that downloads (`update_launcher`, `update_binary`) once a binary is installed; the smoke run (descriptor 0.2.0, core v0.43.1, qemu/KVM guest) saw no `.muse-update-checked-at` and no changed file |

### Status per platform

Each row cites its evidence (committed, or a linked record marked as outside the repository) or says `unverified`. "Section" names a
section of this README; paths are in this repository.

#### Linux x86_64

| Area | Status | Evidence |
|---|---|---|
| Muse install and version banner | verified | `compat/install/`, `compat/RELEASE` |
| Screens, OSC 7501, titles | verified | `compat/screens/`, `compat/osc7501/`, `kit` tests (row "Package (P1)") |
| Hooks and hook environment | verified | `compat/hooks/`, rows "Hooks" and "Hook environment" |
| Session store and identity | verified | `compat/sessions/`, row "Identity and resume (P2, `scripts/smoke`)" |
| Launch, input refusal, resume, recovery (echo provider or stub) | verified | rows "Launch (P1, `scripts/smoke`)", "Recovery and profile key (P3, `scripts/smoke`)", "Input on the approval dialog (stub, `scripts/smoke`)"; the smoke output itself is not committed |
| Real model: plain turn, approval, question, subagent, resume | verified | section "Real model, Linux (#28)", `compat/real/linux/` |
| `/clear` moves the session reference | not working (evidence only) | scenario 7 of "Real model, Linux (#28)", `compat/real/linux/7-1/` |
| Install of 0.1.0 by id (core v0.43.1) | verified (record outside the repository) | [issue #5 comment](https://github.com/pohunekd/plugin-muse-code/issues/5#issuecomment-7038915694); admission run in [pohunek-plugin-index#10](https://github.com/pohunekd/pohunek-plugin-index/pull/10); not committed under `compat/` |
| Install of 0.2.0 by id from the official index | unverified | no run found; the index entry is `official/pohunek.runtime.muse/0.2.0.toml` in `pohunekd/pohunek-plugin-index` |
| Checkout-trust positive case (listed public checkout launches with the flag) | unverified | section "What the package does" |
| Transcript attribution of a Muse started outside Pohunek | unverified | section "Unverified" |
| Approval variants beyond a single-stage shell command, compaction hooks, `StopFailure`, `Interrupt` | unverified | section "Unverified" |

#### macOS arm64

| Area | Status | Evidence |
|---|---|---|
| Muse install and version banner | verified | `compat/macos-arm64/install/` |
| Screens (login, api-key, trust, idle, working, done, update-notice), OSC 7501, titles | verified | `compat/macos-arm64/screens/`, `compat/macos-arm64/osc7501/`, section "macOS arm64" |
| Credential backend with the file backend forced | verified | `compat/macos-arm64/sessions/credential-backend-*.txt` |
| Default-HOME tree | verified | `compat/macos-arm64/sessions/default-home-tree.txt` |
| Package read of the committed macOS screens | verified | row "Package (P1)", `kit` tests |
| Hooks, session resume, fork | unverified | section "macOS arm64" (not captured) |
| Stub screens, pane process | unverified | section "macOS arm64" (not captured) |
| Default Keychain credential backend | unverified | section "macOS arm64" |
| Real-model run | unverified | section "Unverified" |
| Install of 0.1.0 by id (core v0.43.1) | verified (record outside the repository) | [issue #5 comment](https://github.com/pohunekd/plugin-muse-code/issues/5#issuecomment-7038915694); not committed under `compat/` |
| Install of 0.2.0 by id | unverified | no run found |
| Package in a live pohunek session | unverified | section "Unverified" (P4) |

### macOS arm64

Captured on a macOS 27.0.1 arm64 host in a throwaway HOME under the sandbox profile above; evidence in `compat/macos-arm64/`.

| Area | Result |
|---|---|
| Release | Same release `1.4.14-R7309.1` and the same launcher (sha256 equal); the binary is a 423,687,488-byte Mach-O build |
| OSC 7501 | Identical to Linux: probe `ESC ] 7501 ; ? ESC \` at startup, records only after it is answered, `app=muse`, states `idle`, `working`, `done`; terminal title is the directory name with a braille spinner while working |
| Screens | Trust, login and api-key (not at width 20) screens match Linux. The idle, working and done composers carry an extra divider row `── Voice input (⌥ + v to start) ──` above `❯` |
| Launcher notice | `Muse Code updated A -> B` as on Linux |
| Credential backend | With `TBH_CREDENTIAL_BACKEND=file` the session record reports `credential_backend` `file` and `keychain_fallback_reason` `none`, in the default-HOME run and in the turn scenario |

Not captured on macOS: hooks, session resume and fork, the stub screens (no `socat`), the pane process (`ps` is refused inside the sandbox), and the default Keychain backend (the file backend was forced). The default-HOME tree (`sessions/default-home-tree.txt`) is captured. The rest stays unverified there.

### Real model, Linux (#28)

One manual run of `scripts/real-run` on 2026-11-05: Muse Code 1.4.14 with
`muse-spark-1.3-contributor`, `--reasoning-effort medium`, `--approval-judge
off`, contributor mode off (Meta accepted the model without
`--contributor-mode on`), through an isolated daemon of core 0.39.0, in a
throwaway repository holding one synthetic `README.md`. Evidence in
`compat/real/linux/<scenario>-<run>/`. Scenario 1 ran twice. Run 1 (`1-1`)
reads `fail` in its `result.json` because the runner revision of that run
(not committed) checked for no `PreToolUse` on any thread (check
`no-pretooluse`), and the observer threads called `submit_reminder_decision`;
the root-only count of the committed runner (`no-root-pretooluse`),
re-derived from the committed hooks, finds 0 root `PreToolUse` calls, and every other check of `1-1` passed.
Scenarios 6 and 7 continue the session of `1-1`. Run 2 (`1-2`) ran after the
check was limited to the root thread, in a new session that 6 and 7 never
touched. The same revision scored `2-1` and `3-1` by an all-thread count
(check `one-bash-pretooluse`), which passed only because the observer calls
came after the dialog; the root-only count re-derived from their hooks is one
root `PreToolUse` (`bash`) each. Dialogs were answered through `pohunek
attach`. 9 turns, 40 model calls (root, observers and the subagent). The spend
estimate from `PostLLMCall` usage (`spend.json`) is 1.20 USD, an upper bound:
all 830,963 input tokens priced as uncached (247,274 were cache reads) and
21,706 output plus 16,583 reasoning tokens as output, at the Muse Spark list
price. The `run_spend` inside each `result.json` was written during the run
and its `cached_tokens` counts the cache reads twice (Muse reports them in
two fields with the same value). The provider's own figure was not read.

| # | Scenario | Result |
|---|---|---|
| 1 | Plain turn | Pass (`1-2`; `1-1` reads `fail` only on the all-thread check above): activity `working` then `idle`, `◆ PONG`, `SessionStart` `source=startup`, the native reference is a UUIDv7 equal to the newest session directory; 1 root step, 16 s (`1-1`: 1 root step, 17 s). In both runs the root thread called no tool; the observer threads called `submit_reminder_decision` (`PreToolUse` on their own thread ids) |
| 2 | Approval, allow once | Pass: `blocked` on `Would you like to run the following command?` with the stage argv and `Allow this stage once (y)`; Enter through attach ran `echo approval-probe > approval-probe.txt` in the repository, `◆ DONE`, `idle`; 2 root steps, 31 s; one root `PreToolUse` (`bash`, workdir the repository); no `Notification` hook for the dialog |
| 3 | Approval, abort | Pass: the same dialog; Escape shows `denied` / `approval aborted`, no file is written, the model replies without retrying (one root `PreToolUse`), `idle` within the 60 s window after the Escape; 2 root steps, 48 s; no `Notification` hook |
| 4 | Question picker | Pass: `request_user_input` draws `Which colour?` with `red`, `blue` and Muse's own `None of the above`; `blocked` on `Enter to select`; Enter through attach answers `red`, `◆ red`, `idle`; 2 root steps, 42 s; the picker fires a root `Notification` (`notification_type` `question_prompt`) and no `PreToolUse` |
| 5 | Subagent | Pass: the model calls `subagent_spawn` (with `tool_input.role`) and `subagent_wait`; `SubagentStart` and `SubagentStop` carry no role, `subagent_id` (the spawn handle `subagent_wait` takes, also the subagent `id` in `session list`) and `child_session_id` (the child's session, equal to the hook's `session_id`); `session list` shows one subagent with `lifecycle` `completed`, `provider` `muse`, `parent_id` equal to the root's native reference; `◆ PARENT-DONE`; 3 root steps, 44 s |
| 6 | Stop and resume | Pass, on the session of `1-1`: after `session stop` and `session resume` the process runs `muse-bin-<release> <profile args> -c managed_hooks_env_vars=[...] resume <native id>`, `SessionStart` reports `source=resume`, the answer to the follow-up question is `◆ PONG`, the reference is unchanged; 1 root step, 21 s |
| 7 | `/clear` | Evidence, not a pass, on the session of `1-1`: `/clear` prints `started a fresh session` and `muse resume <old id>`; the new session's `SessionStart` (`source=clear`, a new id with its own session directory) carries no `POHUNEK_*` variable, so the reference stays on the session before `/clear` (F8, core issue C-B); `◆ FRESH`; 1 root step, 19 s |

Across the committed runs `state_source` was `osc_progress` in 89 samples, `process` in
3 and `screen` in 2. Under Pohunek the hook environment also held `LANG`,
`LOGNAME`, `OLDPWD`, `SHELL` and `TMPDIR` besides the names in the Hook
environment row. After the run the launcher had recorded no update check and
the install files were unchanged, with the network reachable.

### Unverified

- On macOS: hooks, session resume and fork, the stub screens, and the Keychain
  credential backend.
- Real approval variants beyond the single-stage shell command (`Always allow
  in this workspace`), `PostToolUseFailure`, compaction hooks, `StopFailure`,
  `Interrupt`.
- With a real model: transcript attribution of a Muse started outside Pohunek,
  and `session input` refused while the approval or question dialog shows (the
  real run answered every dialog through `pohunek attach`).
- A real-model run on macOS.
- When `SessionStart` is reported: the captures always include a turn, so reporting at launch versus with the first turn is not shown.
- That `Interrupt` and `ToolUseStart` hooks need `async: true` (a startup warning in an earlier exploration, not committed).
- The API-key prompt at width 20 (the wrapped login text defeats the kit's wait).
- Whether `TBH_MANAGED_HOOKS_PATH` overrides a `managed_hooks_path` set in
  `settings.json`.
- The terminal-side update banner driven by the release manifest (`urgency`,
  `notification_text`); the launcher's own update notice is captured.
- That `MUSE_NO_AUTO_UPDATE=1` leaves the network untouched for the binary itself (the launcher part is read from its source and observed; the namespace has no route, so an attempt would fail silently).
- The update-notice rule `launcher_update_notice` in a live session: the kit test reads the captured launcher line alone, as the daemon sees it before the TUI draws. No live pohunek session was observed reading `working` on it.
- `compat/screens/update-notice/120.txt` has Muse's `system SSH configuration projection omitted` notice in its footer, and no other committed screen does. That file comes from the user-namespace capture, not the VM run; that this run type causes the notice is unverified (`clear/120.txt` is also a user-namespace capture and lacks it). The notice line itself is unaffected. A VM recapture is not done.
- Any macOS behaviour of the package in a live session (P4); the kit reads the committed macOS screens only.

Prior art cited by the plan (agent-deck, par-term, Zentty, Paradev, t3code,
openclaw) was not re-verified here.
