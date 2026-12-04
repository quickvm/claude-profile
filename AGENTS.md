# claude-profile — Agent Instructions

## Project overview

`claude-profile` is a small CLI tool that launches Claude Code with an isolated
`CLAUDE_CONFIG_DIR` per named profile. Each profile stores its own credentials,
session history, and settings, letting users maintain multiple Claude accounts
without re-authenticating.

The entire implementation lives in `src/claude_profile/__init__.py`. Keep it
small and focused — this is not a framework.

## Dev setup

```sh
uv venv
uv pip install -e ".[dev]"
prek install          # git hook running .pre-commit-config.yaml on every commit
```

## Toolchain

| purpose | command |
|---------|---------|
| lint | `uv run ruff check src/ tests/` |
| format | `uv run ruff format src/ tests/` |
| type check | `uv run ty check` |
| tests | `uv run pytest -q` |

The prek hooks run all of these plus shellcheck, gitleaks (secrets in staged changes) and
check-buildkite (the CI pipeline's schema) on every commit. CI runs the same hooks on every file
in Buildkite: the pipeline uploads `.buildkite/pipeline.yml`, and `.buildkite/run` runs its step
in the image `.buildkite/Containerfile` describes (git, Python 3.13, uv and prek, pinned), on the
cluster's default queue, whose agents hold no secrets. To run the hooks by hand:

```sh
prek run --all-files
```

ruff enforces the limits below (complexity 8, 100-character lines), and
`test_functions_stay_within_the_line_limit` the 100-line function limit. Bump hook versions
with `prek auto-update --cooldown-days 7`, and the dev tools in pyproject's `dev` extra by
hand.

## Architecture

- **Entry point:** `main()` in `src/claude_profile/__init__.py` — dispatches to
  typer subcommands or calls `_launch_profile()` directly for unknown first args. The subcommand
  names live in the module-level `KNOWN_COMMANDS`; every `@app.command` must be listed there or it
  is shadowed by the profile-launch path (a test enforces the two stay in sync).
- **Profile isolation:** `CLAUDE_CONFIG_DIR` env var is set to the profile
  directory before `os.execvpe()` replaces the process with `claude`. No wrapper
  process remains — this is intentional for correct TUI behavior. Agent Vault launches are
  the one exception: `infisical agent-vault run` stays as claude's parent to revoke the session.
- **Settings:** `pydantic-settings` reads `CLAUDE_PROFILE_*` env vars. No config
  file on disk. The per-profile Agent Vault keys live in the profile's `.env` (see below).
- **Linkable dirs:** `LINKABLE_DIRS = ("commands", "skills", "hooks")` centralises which
  directories can be symlinked to `~/.claude`. `hooks` is there because a hook or statusLine
  command written as `~/.claude/hooks/...` resolves to the profile dir inside the sandbox,
  where an unlinked guard hook exits 127 and fails open. The `add` command prompts once per
  dir at creation time. The `links` subcommand manages them afterwards; linking all of them
  skips any with no global counterpart (`_link_dirs`), naming a missing one fails.
  `_launch_profile()` never creates symlinks implicitly.
- **`_setup_dir_link(profile_dir, dir_name, link)`:** helper used by `add` — either
  creates a symlink to the global dir (warns and skips if global dir is absent) or
  creates an empty isolated directory.
- **`links` subcommand:** accepts an optional positional `DIR` argument (one of
  `LINKABLE_DIRS`) and `--link` / `--unlink` bool flags. When `DIR` is omitted the
  operation applies to all linkable dirs. Shows a status table when neither flag is
  given.
- **`env` subcommand:** manages per-profile environment variables stored in
  `<profile_dir>/.env`. Supports `--set KEY=VALUE` (repeatable) and `--unset KEY`
  (repeatable). With no flags, displays a table of current variables.
  `_launch_profile()` loads `.env` into the environment before `execvpe`. `_write_env_file`
  keeps `.env` at mode 0600: it holds tokens, and profile dirs are world-readable like
  `~/.claude`.
- **Sandbox mode (microVM):** a launch can run inside a podman + `krun` microVM instead of on
  the host. `_launch_profile()` asks `_choose_sandbox()` where to run: `CLAUDE_PROFILE_SANDBOX`
  decides when set; otherwise a launch from a terminal (stdin and stdout both TTYs, the same test
  that gives podman `-t`) asks `Run '<name>' in the sandbox?`, defaulting to the profile's
  `.sandbox` marker (created by `add --sandbox`), and a launch without one takes the marker
  without asking, since its stdin is claude's input. Ctrl-C or end of input at the question exits
  1 with "Aborted!", like typer's own prompts. A microVM launch goes to `_launch_sandbox()`, which
  `os.execvpe`s `podman run --annotation run.oci.handler=krun …` in place of `claude`.
- **`build` command:** builds the sandbox image (`settings.sandbox_image`) from the
  packaged build context `src/claude_profile/sandbox/` (`Containerfile` +
  `entrypoint.sh`, shipped as wheel data, located via `importlib.resources`).
- **Sandbox launch (`_build_sandbox_argv`):** the read-write mount is the CWD's git work tree
  (`_sandbox_work_root`: the repo root from a subdirectory, since mounting only the subdir
  beside the real `.git` made git see the rest of the tree as deleted; the CWD itself outside
  a repo), with `-w` still the CWD. `_launch_sandbox` first refuses when that root is `$HOME`
  or above it, or overlaps the profiles dir (`_refuse_home_mount`; a dotfiles repo at `~`
  makes `~` the root). It
  mounts the root at its real host path
  (`-v $PWD:$PWD`, so each `wt` worktree keeps a distinct claude session key), the git
  common dir when it lives outside the CWD (so a worktree's `git`/`wt` work), and the
  profile dir at the in-VM config dir. VM sizing uses `krun.ram_mib`/`krun.cpus`
  annotations, not `--memory`/`--cpus`. `TERM`/`COLORTERM` are forwarded with `-e`; the
  rest of the host environment is not, and `--http-proxy=false` stops podman passing the
  host's `*_proxy` variables (proxy credentials included) in behind the launcher's back. `.env` vars and forwarded tokens go through
  `_secret_env_file`: an unlinked file in the tmpfs `$XDG_RUNTIME_DIR` that podman reads
  as `--env-file /dev/fd/N`, so no value appears in podman's argv (world-readable in
  `/proc/<pid>/cmdline`) or in podman's own environment (where a `.env` written from inside
  the VM could set `LD_PRELOAD` for the host podman). The supervised path passes
  `close_fds=False` so the fd reaches podman.
- **Claude Code version tracks the host:** the image's baked claude would age with every
  release until someone rebuilt, so the VM runs the *host's* binary instead. The native
  installer produces a self-contained executable at `<data>/claude/versions/<version>`
  (`_host_claude_binary` recognises that layout; other install methods return None and the
  image's claude stays in play). `_sandbox_claude_binary` copies it to
  `~/.local/share/claude-profile/claude/<version>` — the mount needs an SELinux `:z`
  relabel and relabelling the user's real install is not ours to do — pruning older
  versions (a `.partial` copy only once the launch writing it has exited). The copy is a reflink
  where the filesystem can (`_clone_or_copy`: `FICLONE`, falling back to a plain copy), so on
  btrfs or XFS it shares the binary's blocks rather than writing 244 MiB per update; Python 3.13's
  `shutil.copy` writes them all. `_sandbox_mounts` mounts that copy read-only at
  `SANDBOX_HOST_CLAUDE` (`/opt/claude-host/claude`). The entrypoint points `~/.local/bin/claude`
  at it before dropping privileges. The copy happens only when the host updates (version dirs are
  immutable). `_build_sandbox_argv` also sets `DISABLE_AUTOUPDATER=1` when the mount is
  present: the VM is ephemeral, so an in-VM update would download a release only to
  discard it, and would move the session off the host's version mid-run.
- **Linked commands/skills/statusline:** `_linked_mounts()` bind-mounts the real target of
  any symlinked `LINKABLE_DIRS` entry or `STATUSLINE_FILE` (e.g. `skills` →
  `~/.claude/skills`) read-only at the link's path, so the symlink resolves inside the VM
  without exposing the global target writable. Only a link whose target is exactly
  `~/.claude/<name>` is mounted: the profile dir is writable from inside the VM, so a link
  aimed anywhere else may have been planted there to get that host path mounted on the next
  launch (it is skipped with a warning, its target passed through `_shown`). `add` symlinks
  `statusline.sh` rather than
  copying it: settings run `~/.claude/statusline.sh`, which inside the VM is the *profile's*
  file (there `~/.claude` is the profile dir), so a copy silently drifted from the host's
  global script. Mounting the global script straight over that path instead would leave an
  empty `statusline.sh` in the host profile dir whenever none exists there, because podman
  creates a missing bind-mount target.
- **Non-root entrypoint is mandatory:** the VM boots as root (`--user=0:0`: `--userns=keep-id`
  would otherwise make it the host UID, which crun 1.31 / libkrun 1.19 honour, skipping the
  entrypoint's root setup); claude refuses `--dangerously-skip-permissions` as root, so
  `entrypoint.sh` drops to a host-UID user (`runuser`) before exec'ing claude. Sandbox
  mode adds that flag unless `sandbox_skip_permissions` is false, the user already passed
  it, or the user passed `--permission-mode` (claude ranks the skip flag above it). The
  sandbox's own flags (this one, `--chrome`, the briefing; `_sandbox_claude_args`) go *before*
  the user's args, so a subcommand's `--` arguments (`mcp add NAME -- CMD`) never pick them up.
- **Sandbox settings:** `podman_bin`, `sandbox_image`, `sandbox_ram_mib`, `sandbox_cpus`,
  `sandbox_skip_permissions`, `sandbox_ssh_agent`, `sandbox_gpg_agent`, `sandbox_clipboard`,
  `sandbox_chrome`, `sandbox_gh`, `sandbox_infisical`, `sandbox_pulumi`, `sandbox_forward_env`,
  and `atuin_mcp`, which host launches use too (all read from `CLAUDE_PROFILE_*`).
- **Agent self-provisioning:** the image bakes common dev tools (`uv`, jq/yq,
  python+pyyaml/jinja2, make/openssl/trash) plus `dnf`-scoped passwordless sudo, so the
  agent installs missing tools ad-hoc (`sudo dnf install`, `uv tool install`; ephemeral).
  `_build_sandbox_argv` appends `SANDBOX_BRIEFING` via `--append-system-prompt` so the
  agent knows it is sandboxed. The `sandbox-skill` command generates the `sandbox-tools`
  SKILL.md from `SANDBOX_SKILL_TOOLS` filtered by what the image actually has (introspected
  via `podman run … command -v`); `--check` detects drift. Template lives at
  `src/claude_profile/sandbox_skill_template.md`.
- **Nested containers (podman):** the image installs `podman` + `fuse-overlayfs`, scopes
  passwordless sudo to `/usr/bin/podman` (with the `SETENV` tag), and ships
  `/etc/containers/storage.conf` pinning fuse-overlayfs. Containers run **rootful**: a `podman`
  wrapper at `/usr/local/bin/podman` (ahead of `/usr/bin` on PATH) execs `sudo -E /usr/bin/podman`,
  so bare `podman` — including `podman run …` MCP servers — works without config changes; `sudo -E`
  (needing SETENV) preserves the environment so those servers' pass-through `-e VAR` tokens survive.
  The krun guest kernel sees uid 0 as real root, so layer unpack works; rootless podman can't map
  the nested user namespace (`newuidmap … Operation not permitted`) and native overlay isn't
  backable on the virtiofs root.
  `run`/`build`/`pull`, TCP egress, external DNS, and container-to-container name resolution all
  work, because `_build_sandbox_argv` runs the microVM with `krun.use_passt=1` (a real virtio-net
  guest netstack). Without it libkrun defaults to TSI socket impersonation, whose stubbed
  `setsockopt` reads `SO_REUSEADDR` back as 0 (aborting gRPC) and whose AF_INET interception breaks
  container DNS — see the passt-networking note on `_build_sandbox_argv`.
- **Sandbox settings overlay:** claude on the host runs the hooks and statusline command in the
  profile's `settings.json`, so the VM never writes the real file. `_sandbox_settings_overlay`
  writes a copy to the profile's state dir every launch and `_sandbox_mounts` bind-mounts it over
  `settings.json` **inside the VM only**, read-write so in-VM setting writes hit the throwaway
  copy. The copy drops any deny matching `SANDBOX_STRIP_DENY_PREFIXES` (`Bash(sudo`,
  `Read(~/.ssh`, `Edit(~/.ssh`, `Read(~/.aws`): the profile's rules are host-oriented, `deny`
  wins even under `--dangerously-skip-permissions`, and a blanket `Bash(sudo *)` deny blocks the
  sandbox's own scoped `sudo dnf`/`sudo podman`. Host launches keep the sudo deny. A missing
  `settings.json` is created as `{}` so there is a file to mount over (podman would create an
  empty one), and a symlinked one is never read through: the VM could have aimed it at another
  profile's credentials, so the VM gets `{}` and a warning instead. claude's settings writer falls
  back to an in-place write when its rename fails with EBUSY, as it does onto a file mount, so
  in-VM settings changes work.
- **Repo git state:** the work tree and its git dir are mounted read-write, and the host later
  runs commands from git's config and hooks. `_git_state_mounts` covers the repo's git dir and
  each submodule's (`_submodule_git_dirs`, nested ones and names with slashes included; links
  under `modules/` are skipped so one cannot pass off another repo's git dir). Each `config` is
  mounted read-only over itself, so the VM cannot set `core.fsmonitor`, `core.sshCommand`, an
  alias or the like, which the host's next git command would run (a shell prompt's `git status`
  is enough, even while the VM runs). A throwaway copy would not help: git writes config by
  renaming a lock file over it, and krun refuses a rename onto any file mount with EBUSY, so
  commands that save config (`push -u`, `branch -u`, `remote add`) cannot save it either way.
  `push -u` and `branch -u` still exit 0 after printing "could not write config file"; `remote
  add` fails. `SANDBOX_BRIEFING` tells the agent. `hooks/` becomes a throwaway copy
  (`_sandbox_hooks_copy`, in the state dir, keyed by the hooks path): the host's hooks still run
  in the VM and `prek install` works there, each launch starts again from the host's, and links
  are copied as links so none is followed into the VM. A symlinked `config` or `hooks` is left
  alone with a warning.
- **Local project settings:** claude loads hooks from `.claude/settings.local.json` at the work
  tree root and at the launch dir (`_local_settings_paths`), and git ignores the file, so a change
  made in the VM would run on the host unnoticed. `_local_settings_mounts` gives the VM a copy of
  each one that exists, never read through a link. Where none exists, mounting one would create it
  on the host, so it is left out and the post-session report below flags one the VM creates.
- **Statusline check:** the VM gets the global `statusline.sh` read-only but can replace the
  profile's link to it, and claude runs the statusline on every host launch. On host launches of a
  profile that is marked for the sandbox or has a sandbox state dir (`_was_sandboxed`; the state
  dir also catches microVM launches of an unmarked profile), `_check_statusline_link` warns unless
  `statusline.sh` is absent or the link to `~/.claude/statusline.sh`.
- **Post-session report:** `.claude.json` stays writable from the VM (a copy would lose the
  session's own state), so supervised launches snapshot what it makes the host run
  (`_host_trust_state`: MCP server definitions at user and project scope, `enabledMcpjsonServers`
  approvals, `enableAllProjectMcpServers`, and which `.claude/settings.local.json` files exist)
  before the VM starts, and `_report_host_trust_changes` lists what was added or changed after it
  exits. Only additions and changes count: claude writes empty approval lists itself, and
  removing a server runs nothing. Names only, never command lines or env, which carry tokens; and
  `_shown` replaces non-printable characters and escapes rich markup, since the names come from
  the VM and printed raw could drive the terminal (OSC 52, for one, writes the clipboard). Exec
  launches have no process left to report from.
- **Shared settings (`shared-settings.json`):** settings every profile should get (hooks, for
  example) live once in `<profiles_base>/shared-settings.json` instead of being copied into each
  profile's `settings.json`. `_shared_settings_args` loads it at every launch, replaces
  `{profile}` in any string with the profile name (so a hook URL can carry
  `?profile={profile}`), and passes the result as `--settings <json>`; claude merges that over
  the profile's own settings, and hook entries from both run. A user-supplied `--settings`
  wins (the shared file is skipped with a warning), and an unreadable or non-object file fails
  the launch. In the sandbox, `_strip_sandbox_denies` drops the same host-oriented denies from it
  as from the settings.json copy. HTTP hooks aimed at `127.0.0.1`/`localhost` mean the host's
  loopback, but inside the VM 127.0.0.1 is the VM itself, and claude refuses HTTP hooks aimed at
  a link-local or private address (only public addresses and `127.0.0.1`/`::1` pass, and it
  checks what a hostname resolves to, so `host.containers.internal` fails too; claude 2.1.327 to
  2.1.329), which rules out `SANDBOX_HOST_LOOPBACK`. So `_rewrite_loopback_hooks` leaves those
  hooks on `127.0.0.1` (`localhost` becomes `127.0.0.1`, with the scheme's port spelled out) and
  returns their ports. `_build_sandbox_argv(loopback_ports=…)`, on both the exec and the
  supervised path, passes them as `CLAUDE_SANDBOX_LOOPBACK_PORTS` and adds `--map-host-loopback`
  even when no agent bridge is active, and `entrypoint.sh` runs a socat per port from the VM's
  `127.0.0.1` to the same port on `host.containers.internal`. It binds as root, so a port below
  1024 works, runs each connection as appuser (`su=appuser`), and drops socat's stderr, which
  would land in claude's TUI; claude reports a failed hook itself.
- **Bridge server (`bridges.py`):** everything the VM reaches on the host — agent sockets and the
  clipboard — goes through one `bridges.BridgeServer` that `_run_sandbox_supervised` runs inside
  the launcher: a TCP listener on `127.0.0.1` (ephemeral port), a daemon thread per connection,
  closed in `finally`. The VM reaches it through `--network=pasta:--map-host-loopback,…`. Loopback
  is open to every local user, every container on the host network and every other sandbox VM, so
  each connection must open with `<token> <service>\n`: the token is 32 random bytes per launch,
  compared with `hmac.compare_digest`, and a wrong token, an unknown service or a client silent
  for `HANDSHAKE_TIMEOUT` is dropped without a reply. `_bridge_services` maps the launch's
  `_Forwarding` to services (`ssh-N`/`gpg` → `unix_relay(host_socket)`, plus `clipboard` and
  `atuin-mcp`), so a
  service the launch didn't enable doesn't exist. The VM gets the port as
  `-e CLAUDE_SANDBOX_BRIDGE_PORT` and the token through the secret env file (`_secret_env_file`),
  never on podman's argv, which every local user can read in `ps`. In the VM, `entrypoint.sh`
  presents each `CLAUDE_SANDBOX_FORWARDS` socket (`guest_path=service`) with
  `socat UNIX-LISTEN:…,perm=0600` → `EXEC:bridge-connect <service>`; `bridge-connect`
  (`/usr/local/libexec/claude-sandbox/`) opens the connection with bash `/dev/tcp`, sends the
  handshake and relays with `socat - FD:3`. The `wl-paste` shim sends the handshake itself. The
  host needs no socat. Because the server lives in the launcher, bridged launches supervise podman
  (`_run_sandbox_supervised`) instead of `execvpe`. While it waits, SIGTERM and SIGHUP are passed
  on to podman (`_wait_forwarding_signals`) rather than killing the launcher, which would leave
  the VM running without its bridges.
- **atuin's MCP server (`atuin_mcp`):** atuin's MCP server reads atuin's databases on the
  host, and host and VM launches share `.claude.json`, so claude-profile adds the server itself,
  as `--mcp-config=<json>` (`_atuin_mcp_config`). The `=` form matters: `--mcp-config` takes
  several values, and with a space claude reads a following prompt or subcommand as one more
  config file. A host launch runs `atuin mcp` directly. A microVM launch runs `bridge-connect
  atuin-mcp` in the VM (`SANDBOX_BRIDGE_CONNECT`; claude passes its environment, the bridge port
  and token included, to MCP servers), and the bridge's `atuin-mcp` service
  (`bridges.stdio_program`) starts `atuin mcp` on the host with the connection as its stdin and
  stdout, after the handshake, which `read_line` reads without consuming more, and with
  `CLAUDE_CONFIG_DIR` set to the profile dir. The VM gets the MCP tools; atuin's databases and
  sync key stay on the host. With the setting on and no `atuin` on PATH, `_atuin_mcp_enabled`
  warns and the launch goes on without it.
- **SSH agent forwarding (`sandbox_ssh_agent`):** a microVM can't bind-mount the agent
  socket (separate kernel), so `_ssh_agent_sockets()` probes the candidates (the active
  `SSH_AUTH_SOCK` agent + 1Password) with `ssh-add -l`, drops dead ones (a stale socket
  whose agent doesn't answer would surface in-VM as "communication with agent failed") and
  orders keyed agents first so the VM's `SSH_AUTH_SOCK` holds keys. Each live agent becomes a
  bridge service (`ssh-0`, `ssh-1`, …) and the entrypoint sets `SSH_AUTH_SOCK` to the first.
  The guest sockets live in `SANDBOX_AGENT_DIR` (`/run/claude-sandbox/ssh-agent-N.sock`), not
  at the host's path: the entrypoint chowns each socket's parent dir, and when the host socket
  sits directly in `/run/user/<uid>` that made gpg move its socket dir there and miss the GPG
  bridge.
- **known_hosts persistence:** `_sandbox_mounts` mounts a copy of the host's `~/.ssh/known_hosts`
  (`_host_file_copy`, refreshed every launch: `:z` on the real file would relabel it from
  `ssh_home_t` for containers) read-only as the VM's *global* known_hosts
  (`/etc/ssh/ssh_known_hosts`, for verification)
  and a per-profile writable `known_hosts` (`_sandbox_known_hosts`, in the state dir) as the
  *user* file, so
  ssh records newly accepted host keys there and they persist across launches — the host's
  real file is never written by the sandbox.
- **GPG agent forwarding (`sandbox_gpg_agent`):** the bridge's `gpg` service, forwarding the
  host gpg-agent restricted socket (`gpgconf --list-dirs agent-extra-socket`) to the in-VM
  `GNUPGHOME/S.gpg-agent` and seeding a fresh GNUPGHOME with the host's public keys
  (`gpg --export`, written to the data dir and mounted read-only at `SANDBOX_GPG_PUBKEYS` by
  `_gpg_pubkeys_mounts`, imported by `entrypoint.sh`; a file because a keyring easily
  outgrows the 128 KiB Linux allows one env string). Signing runs on the host,
  so secret keys/smartcard never enter the VM. `_sandbox_mounts` also bind-mounts a copy of
  `~/.gitconfig` (`_host_file_copy`, for the same relabelling reason) read-only so signing
  config applies. Its `include`/`includeIf` files are not
  mounted, and a `gitdir:~/` condition could not match in the VM anyway (`~` is
  /home/appuser there), so `_git_identity_mounts` resolves `GIT_IDENTITY_KEYS` for the CWD on
  the host, writes them to a file in the data dir that first includes the mounted
  `~/.gitconfig`, mounts it and points `GIT_CONFIG_GLOBAL` at it, so the values act as global
  config and a repo's own config still wins. `GIT_SIGNING_KEYS` join only when GPG is
  forwarded (`_Forwarding.gpg()`) and `gpg.format` is openpgp. `_Forwarding` carries
  `(host_socket, guest_path, service)` tuples shared by both SSH and GPG plus `clipboard` and
  `chrome` flags; `active()` reports whether the launch needs the bridge server. The in-VM env
  (`CLAUDE_SANDBOX_FORWARDS`, `SSH_AUTH_SOCK`, `GNUPGHOME`, `CLAUDE_SANDBOX_GPG_PUBKEYS_FILE`)
  is built by `_forwarding_env`.
  The seeded GNUPGHOME also gets a `gpg.conf` carrying **`no-autostart`**, without which the
  forward dies partway through long sessions: `S.gpg-agent` in the VM is the bridge socket, not
  an agent, so any moment the host end is unreachable (the host gpg-agent restarting is enough)
  makes a request over it return EOF, and gpg's default autostart answers EOF by launching a
  local agent that unlinks the bridge socket and binds its own. The guest socat keeps listening
  on the orphaned inode, so every later gpg call silently reaches the local keyless agent and
  signing stays broken even after the host recovers. `no-autostart` turns that into a plain
  transient failure the next call recovers from — the host side (`bridges.unix_relay`) opens the
  agent socket afresh for each connection, so it already picks up a restarted agent on its own.
  (`gpg-connect-agent` reads no options file and still autostarts; pass it `--no-autostart` when
  poking at the agent by hand.)
  The other way the forward goes missing is at launch: gpgconf reports the extra-socket path
  whether or not an agent is running, but the socket only exists while one is, and nothing says
  the host has used gpg yet this login. `_gpg_extra_socket` therefore runs `gpgconf --launch
  gpg-agent` when the socket is absent and re-checks; if it is still missing, `_build_forwarding`
  warns rather than skipping GPG silently, which used to leave a whole session with no GPG and no
  indication why.
- **Clipboard bridge (`sandbox_clipboard`):** Claude Code reads a pasted image on Linux by
  shelling out to `wl-paste`/`xclip`, but the microVM has no display. Rather than forward the
  whole Wayland compositor (waypipe would also hand the sandbox screen capture and keystroke
  injection — a practical escape), a scoped bridge carries only clipboard bytes: an in-VM
  `wl-paste` shim (`src/claude_profile/sandbox/wl-paste`) sends its args to the bridge's
  `clipboard` service (`bridges.clipboard`), which runs only read-only `wl-paste` invocations
  (`CLIPBOARD_FLAGS`, `CLIPBOARD_TYPE_PREFIXES`) and replies with a status line — `OK` then the
  bytes, or `ERR …`, on which the shim exits non-zero as `wl-paste` would. `_run_sandbox_supervised`
  checks the host has `wl-paste` first. Read-only: the sandbox reads the clipboard but cannot
  write it or reach any other Wayland protocol. The shim is inert unless the launch enabled the
  service.
- **Claude in Chrome (`sandbox_chrome`):** claude reaches the Chrome extension through
  Anthropic's account-level cloud bridge (`wss://bridge.claudeusercontent.com`): claude and the
  extension each connect to it with the same claude.ai login, and claude lists the browsers
  connected for the account (`/chrome` shows "Browser: Browser 1" and "Select browser…", which
  exist only for bridge connections). A sandboxed session therefore drives the host's Chrome with
  no local plumbing; verified with claude 2.1.295, where `--chrome` alone opened a page in host
  Chrome from a VM. `sandbox_chrome` adds `--chrome` (see the gates below) and checks the OAuth
  scope. `/chrome` in the VM says "Extension: Not detected" because that check looks for the
  extension in a local browser profile; the tools work regardless. The bridge authenticates with
  the profile's login, which the VM holds, so anything in the VM can use the browser through it
  with `claude --chrome`, whether or not `sandbox_chrome` is set; the extension's site permissions
  are the limit.
- **Chrome enablement gates (why it says "Disabled"):** claude gates Claude in Chrome behind
  several checks, in this order: an **OAuth scope** check (`KYn()` — the token must carry one of
  `user:profile`/`user:office`/`user:ccr_inference`), then the `--chrome` flag, then
  `CLAUDE_CODE_ENABLE_CFC`, then `dn()` (`!isInteractive`), and only then the profile's
  `claudeInChromeDefaultEnabled`. Two of those bite the sandbox: a profile authenticated with a
  **setup-token gets `user:inference` only**, so Chrome reports "Disabled" whatever else is set
  (fix: `CLAUDE_PROFILE_SANDBOX=0 claude-profile <name> /login` for a full OAuth login —
  `_warn_missing_chrome_scope` checks this at launch and points at the fix); and the sandbox
  launch trips `dn()`, which sits ahead of the config default, so `_sandbox_claude_args` adds
  `--chrome` (checked before `dn()`) whenever `sandbox_chrome` is set.
- **Protecting the host's native-host wrapper:** the profile is mounted as the in-VM config dir,
  so an in-VM "Install Chrome extension" rewrites `<profile>/chrome/chrome-native-host` to an
  in-VM path (`/home/appuser/…`). Chrome's manifest on the **host** points at that same wrapper,
  so the in-VM install silently breaks the host's Chrome integration — Chrome can no longer spawn
  the native host. `_sandbox_chrome_overlay` masks the dir with a per-launch throwaway
  (`chrome/` in the profile's state dir) mounted over `<config>/chrome`, keeping in-VM installs
  in the VM.
- **Sandbox state dir (`_sandbox_state_dir`):** every file the launcher generates for a
  profile's sandbox (the settings overlay, the chrome dir, the user `known_hosts`, the
  storage.conf overlay) lives in `<data dir>/profiles/<name>/`, never in the profile dir.
  The profile dir is mounted read-write, so a generated file kept there could be swapped for
  a symlink from inside the VM, and the next launch would write through it or mount its
  target (`~/.bashrc` as known_hosts, `~/.ssh` as the chrome dir). Files in the state dir
  are bind-mounted one by one: the VM can change their contents but not replace them.
- **GitHub CLI (`sandbox_gh`):** the image bakes `gh`, and enabling `sandbox_gh` forwards your
  GitHub login into the VM. `gh` keeps its token in the system keyring (or `hosts.yml`), which a
  microVM can't reach, so `_with_gh_token` reads it on the host via `gh auth token` and injects it
  as `GH_TOKEN` (the env var gh reads natively) into the sandbox env — no config mount. A
  missing/failed token warns and continues (gh stays unauthenticated). The token grants the
  sandbox whatever the login's scopes allow, so it is opt-in.
- **Infisical (`sandbox_infisical`):** the image bakes the `infisical` CLI; `sandbox_infisical` is
  an allowlist (comma-separated exact emails, or domains matching the email's domain or the
  login's host and their subdomains) of infisical logins to forward. The
  CLI stores each login as a JSON `UserCredentials` blob in the OS keyring (service `infisical-cli`,
  keyed by email), which a microVM can't reach. `_infisical_logins()` matches the allowlist against
  the host's `~/.infisical/infisical-config.json` `loggedInUsers`, reads each match's token from the
  keyring via `secret-tool`, and drops any whose access JWT is expired (the CLI can't refresh, so an
  expired login is dead until `infisical login`). `_with_infisical_env` forwards the primary (active
  login if allowlisted, else first) as `INFISICAL_TOKEN` + `INFISICAL_API_URL`/`INFISICAL_DOMAIN` (so
  zero-flag use works) and all matches as `CLAUDE_SANDBOX_INFISICAL` (JSON) for `--token`/`--domain`
  targeting; `_infisical_briefing` appends a usage note to the system prompt. Env-only, keyring
  untouched. `INFISICAL_API_URL` (not the newer `INFISICAL_DOMAIN`, unsupported on older CLIs) is the
  reliable domain override, and it beats a repo's `.infisical.json`, so non-primary orgs need an
  explicit `--domain`. Each token grants full access to that login's secrets, so it is opt-in via
  explicit allowlist.
- **Pulumi (`sandbox_pulumi`):** the image bakes the `pulumi` CLI; enabling `sandbox_pulumi` forwards
  your Pulumi Cloud token into the VM. `pulumi` keeps the token in `~/.pulumi/credentials.json` (a
  plaintext file, not a keyring), which a microVM can't reach, so `_pulumi_token` reads it on the
  host — the `accessTokens[current]` entry, only when the current backend is an https (Pulumi Cloud)
  URL; self-managed backends (`s3://`, `file://`) have no token — and `_with_pulumi_token` injects it
  as `PULUMI_ACCESS_TOKEN` (the env var pulumi reads natively). A missing token warns and continues.
  The token grants full access to the account's stacks, so it is opt-in.
- **MCP servers & host env forwarding (`sandbox_forward_env`):** the profile's `.claude.json` is
  mounted, so claude in the VM sees the configured MCP servers. HTTP servers work over the VM's
  egress; `podman run …` servers work via the podman wrapper above. Servers that pass a secret
  through as `-e VAR` need that host var inside the VM: `sandbox_forward_env` is a comma-separated
  list of env var names, and `_with_forwarded_env` copies each one present in the host environment
  into the sandbox. A name the profile's `.env` already supplies (`claude-profile env --set`) is
  left alone rather than warned about — it reaches the VM either way, and the host value wins when
  both are set; only names available from neither source warn and skip. Servers that bake values
  into the config's `env`
  block (e.g. the victoria* servers) already travel with the mounted config. See the image-cache
  bullet to avoid re-pulling container MCP images each launch.
- **Ancestor `.mcp.json` (`_mcp_json_mounts`):** the mounted `.claude.json` is not the only place
  claude finds MCP servers — it also walks *up* from the CWD reading project-scoped `.mcp.json`
  files, so a `~/.mcp.json` configures every project beneath it. Only the CWD itself is mounted, so
  those ancestors are invisible in the VM and their servers silently disappear (the symptom: a
  server that works on the host is simply absent in the sandbox, with no error). `_ancestor_mcp_json`
  collects the files above the CWD — ones at or below it already ride along on the CWD mount — and
  `_mcp_json_mounts` bind-mounts each at its host path, so claude's upward walk resolves exactly as
  it does on the host. Read-only: a sandboxed agent has no business rewriting the MCP config shared
  by every project under that directory. `_mcp_container_images` reads them too, so a container
  server declared there is cacheable by `sandbox-cache` rather than re-pulled every launch.
- **Host CA trust (`_ca_trust_mounts`):** the image ships only public roots, so anything served by a
  private CA (internal registries, git remotes, APIs) fails TLS in the VM. When the host has custom
  anchors (`SANDBOX_CA_ANCHORS`, `/etc/pki/ca-trust/source/anchors`), the launcher mounts them and
  the host's extracted bundles (`SANDBOX_CA_EXTRACTED`, `/etc/pki/ca-trust/extracted`: its system
  roots merged with those anchors by its own `update-ca-trust`) at the same paths, so the bundles'
  relative links and every path the image's tools use (`/etc/pki/tls/cert.pem`, `ca-bundle.crt`)
  resolve to the host's trust store. Running `update-ca-trust extract` in the VM instead took
  about 7 s of every launch (boot to exit fell from 13.7 s to 4.6 s on a host with six anchors).
  Anchors with no extracted dir trust nothing, so that case warns and mounts neither. Uniquely
  among the mounts these use plain `:ro` with **no `:z`**: relabelling is for paths the container
  writes, SELinux already lets containers read `cert_t`, and `:z` would relabel root-owned system
  dirs out from under the host's own TLS clients (and fail outright for a rootless podman that
  cannot chcon them). Node and Python ignore the system store entirely, which would leave `npx` MCP
  servers still failing, so after dropping privileges the entrypoint points
  `NODE_EXTRA_CA_CERTS`/`SSL_CERT_FILE`/`REQUESTS_CA_BUNDLE` at the extracted bundle when the
  anchors are mounted; an explicitly forwarded value wins. No-op when the host has no custom
  anchors.
- **MCP image cache (`sandbox-cache`):** container MCP images would be re-pulled every launch (the
  VM is ephemeral). `claude-profile sandbox-cache <name>` discovers the podman/docker MCP images from
  the profile's `.claude.json` and any ancestor `.mcp.json` (`_mcp_container_images`), pulls them
  into a shared host store
  (`~/.local/share/claude-profile/image-store`, overlay+fuse-overlayfs to match the VM) and
  `podman unshare chmod -R a+rX`s it so the VM's mapped root can read it. When the store is
  populated, `_image_cache_mounts` bind-mounts it read-only at `SANDBOX_IMAGE_STORE` plus a
  generated storage.conf overlay with `additionalimagestores`, so in-VM podman finds images locally
  (no pull); an empty/absent store leaves the pull-on-demand default. Read-only and shared, so
  parallel worktree sandboxes can't corrupt it.
- **Pinned launch files:** `_launch_state_mounts` mounts the profile's `.sandbox` marker and
  `.env` read-only over themselves (creating an empty 0600 `.env` if missing). Otherwise an
  agent could delete the marker, so the next launch defaulted to the host (and one without a
  terminal silently ran there), or plant `LD_PRELOAD` and the like in `.env` for that launch.
  `_load_profile_env` refuses a `.env` that is a symlink (its target's KEY=VALUE lines would
  reach the VM, and `env --set` would overwrite the target), and `_sandbox_marked` counts even a
  dangling marker link.
- **Agent Vault (`_split_agent_vault`, `_route_agent_vault`):** a profile opts in with
  `CLAUDE_PROFILE_AGENT_VAULT_*` keys in its `.env`: `BUNDLE` switches it on and then needs
  `PROJECT_ID` (CLI 0.45 looks the bundle up in that project), `PROXY` and `CA_FINGERPRINT`;
  `INFISICAL_PROFILE`, `NO_PROXY` and `TTL` are optional. They are there, not
  in `CLAUDE_PROFILE_*` env vars, because they differ per profile, and because `.env` is pinned
  read-only in the VM: a config the VM could plant would send the next launch, and the real session
  it mints, to a proxy and CA of its choosing. `_split_agent_vault` strips them from claude's env
  and fails the launch on an unknown key (even with `BUNDLE` unset, so a typo can't switch the vault
  off), a missing required one, or a `TTL` that `AGENT_VAULT_TTL` doesn't match (the form the CLI
  documents, a whole number and `m`, `h` or `d`, or `never`: Infisical's `ms()` parser takes more
  forms, but it takes each of these, and none is under its one-minute minimum). `_route_agent_vault`
  runs a pre-flight (`_agent_vault_preflight`: the CLI is installed, and the proxy's
  `/_agent-vault/ca`, fetched with no proxy, matches the pin). If it passes, `_exec_agent_vault_run`
  execs `infisical agent-vault run --project-id … --access-bundle … --ttl <TTL> --no-proxy
  <AGENT_VAULT_NO_PROXY plus the NO_PROXY key> -- claude-profile <name> <args>` with
  `AGENT_VAULT_RUN_ENV=<name>`, and with `CLAUDE_PROFILE_SANDBOX` set to where the launch chose
  to run (it asks before the pre-flight), so the child runs there without asking again. The CLI
  mints the session with the user's Infisical login, checks the pin again, and revokes the session
  when its child exits, SIGHUP and SIGTERM included (checked with CLI 0.43.140). Infisical can't
  extend a session (its `PATCH` sets only the label and metadata), and a new session is a new
  token, which the proxy URLs claude and its children copied at start can't pick up, so the TTL
  has to outlast the launch. `AGENT_VAULT_DEFAULT_TTL` is `90d`: a launch ends with its machine's
  boot at the latest, and hadron's longest uptime in 233 days of metrics was 42 days. At `7d`,
  launches older than a week got a 403 for every proxied request, and the agent saw only "Proxy
  refused to open a tunnel". It isn't the CLI's default `never`, because the TTL still ends the
  sessions the CLI can't revoke: one whose CLI was killed (a hard reset), or one whose launch
  exits while no Infisical login is valid. The CLI never renews a login (`JWT_AUTH_LIFETIME`, 10d
  by default), but it loads the current one when it revokes, so a login renewed during the launch
  still revokes (`revocationToken` in CLI 0.45.11). If the pre-flight fails, the launch
  goes ahead without the vault: a red banner, and in the VM `CLAUDE_SANDBOX_AGENT_VAULT=unavailable`
  plus `AGENT_VAULT_UNAVAILABLE_BRIEFING`. The child launch matches its own name in
  `AGENT_VAULT_RUN_ENV` (another profile's doesn't count, so a launch from inside a session mints
  its own), and `_take_agent_vault_session` pops the CLI's variables from `os.environ`, so podman,
  git and gh run with the host's own environment. It pops `CLAUDE_PROFILE_SANDBOX` too: inherited,
  it would decide where every launch started from that claude runs. The CLI's CA file holds only
  the proxy's root, which breaks direct HTTPS in curl, git and Python, so `_agent_vault_ca_bundle`
  writes the system bundle (`_system_ca_bundle`) plus that root to the data dir, named by content.
  Host launches give claude the CLI's variables with every CA variable on that bundle
  (`_agent_vault_host_env`). Sandbox launches (`_with_agent_vault`) put the proxy URLs in the
  secret env file (`OPENCLAW_PROXY_URL` stays out), add the host loopback to `NO_PROXY`, set
  `NODE_USE_ENV_PROXY=1`, point the CA variables at `SANDBOX_VM_CA_BUNDLE`, and mount the bundle
  there read-only after `_ca_trust_mounts`, so every default path in the image trusts the proxy's
  CA without an entrypoint change. Placeholder tokens are ordinary `.env` values. podman runs
  without the proxy, because the proxy decrypts every host and containers and build steps
  don't trust its CA: host launches put `_write_podman_shim`'s `podman` first on claude's PATH
  (the real podman is looked up with the shim's dir left out, so a launch from inside a
  session doesn't point the shim at itself), and in the VM `podman-wrapper` unsets the four
  proxy variables. Both keep them when the command has `--http-proxy=true`, podman's own flag
  for passing the proxy in, which is how an MCP server holding a placeholder asks to be
  brokered. When podman's first argument is `run` or `create`, such a command also gets, right
  after it, `--volume $SSL_CERT_FILE:AGENT_VAULT_CONTAINER_CA:ro,z` and an `--env` per CA
  variable pointing there, so the container trusts the proxy. The wrapper spells out that path
  and those variables itself; `PODMAN_PROXY_CASES` checks both scripts against the constants.
  A containers.conf can't do this: its `[containers]` settings don't reach build steps, its env
  loses to an image's own `ENV` (github-mcp-server sets `SSL_CERT_FILE`), and `[engine] env`
  doesn't change podman's own environment, which `-e NAME` and build steps copy from.
- **`sandbox` subcommand & override:** `sandbox <name> --on/--off` toggles the `.sandbox`
  marker on an existing profile, which is the launch question's default (shows that default
  when no flag). The `CLAUDE_PROFILE_SANDBOX` override (`settings.sandbox`, a tri-state
  `bool | None`, named by `SANDBOX_OVERRIDE_ENV`) decides without asking when set; otherwise
  `_choose_sandbox` asks or takes the marker (`_sandbox_marked`, which uses `lexists` so a
  dangling marker link counts, failing safe). The status, `--on`/`--off` and `list` print
  `_sandbox_override_note` while the override is set, or they would show the marker while
  launches did something else; `list` and `_was_sandboxed` read the marker the same way the
  launch does. `--on` replaces a linked marker rather than `touch` its target.

## Conventions

- Follow the global standards in `~/.claude/CLAUDE.md`.
- ≤100 lines per function, ≤8 cyclomatic complexity, 100-char line length.
- No relative imports.
- Fail fast with clear messages; never swallow exceptions.
- No speculative features — only implement what is explicitly requested.
