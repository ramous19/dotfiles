# dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/) and
[mise](https://mise.jdx.dev/), designed for fast bootstrap of a new dev
machine across **WSL Ubuntu**, **native Ubuntu/Debian**, and **Arch Linux**.
Codespaces- and Dev Container-ready out of the box.

## Quick start

One-liner on a fresh machine:

```bash
curl -fsSL https://raw.githubusercontent.com/ramous19/dotfiles/main/setup | bash
```

Or, manually:

```bash
git clone https://github.com/ramous19/dotfiles ~/.dotfiles
~/.dotfiles/setup
```

This will:

1. Install `curl`, `git`, and any other missing prerequisites.
2. Install [chezmoi](https://www.chezmoi.io/) into `~/.local/bin`.
3. Run `chezmoi init --apply ramous19`, which:
   - Prompts once for your git name, git email, and a few toggles. Every
     answer is typed and confirmed with Enter (`yes`/`no`, `ff`/`rebase`/`merge`),
     never a single keypress.
   - Clones this repo into `~/.local/share/chezmoi`.
   - Writes the dotfiles into `$HOME` (`~/.bashrc`, `~/.vimrc`, `~/.config/...`).
   - Runs every script under [`.chezmoiscripts/`](.chezmoiscripts/) to install
     system packages, [mise](https://mise.jdx.dev) tools, gh extensions, and
     the JetBrainsMono Nerd Font.

When it finishes it prints a short `dotfiles` cheat-sheet and starts a fresh
login shell (`exec bash -l`) automatically. Set `SETUP_NO_EXEC=1` to skip that.

**Machine-only tweaks:** put anything specific to one machine (extra aliases,
work PATH entries…) in `~/.bashrc.local`. It is sourced last and is never synced
or overwritten.

**Already have a machine set up?** Don't run the full setup; add only what you
want (existing files are backed up first):

```bash
curl -fsSL https://raw.githubusercontent.com/ramous19/dotfiles/main/setup | bash -s -- --existing
# or, once the dotfiles command is installed:
dotfiles init
```

## Repository structure

```
.
├── .chezmoi.toml.tmpl                 # First-run prompts + OS/distro/WSL detection
├── .chezmoiignore                     # Repo-meta files to NOT install into $HOME
├── .chezmoiscripts/                   # Install hooks (run by `chezmoi apply`)
│   ├── run_onchange_before_10-system-packages.sh.tmpl   # apt / pacman + AUR
│   ├── run_once_before_30-mise.sh                       # installs the mise binary
│   ├── run_onchange_after_50-mise-tools.sh.tmpl         # `mise install`, removes old thefuck
│   ├── run_onchange_after_55-blesh.sh.tmpl              # ble.sh (only when enableBle)
│   ├── run_onchange_after_60-gh-extensions.sh           # gh-dash, gh-enhance
│   ├── run_onchange_after_70-fonts.sh.tmpl              # JetBrainsMono Nerd Font
│   ├── run_once_after_80-ssh-key.sh.tmpl                # optional SSH key (asks first)
│   └── run_onchange_after_85-bashrc-hook.sh.tmpl        # keep-your-bashrc mode hook
├── .devcontainer/                     # VS Code Dev Container + Codespaces config
├── .github/workflows/ci.yml           # shellcheck + template rendering matrix
├── dot_bashrc                         # → ~/.bashrc        (skipped if you keep your own)
├── dot_blerc                          # → ~/.blerc         (only when enableBle)
├── dot_bash_carapace                  # → ~/.bash_carapace (carapace init + ble.sh completer)
├── dot_gitconfig.tmpl                 # → ~/.gitconfig     (identity, delta, diffnav pager)
├── dot_bash_logout, dot_profile, dot_inputrc, dot_vimrc
├── dot_config/
│   ├── mise/config.toml               # → ~/.config/mise/config.toml   (cross-distro tools)
│   ├── starship.toml.tmpl             # → ~/.config/starship.toml      (gcloud-ADC opt-in)
│   ├── carapace/specs/dotfiles.yaml   # completion spec for the `dotfiles` command
│   ├── tmux/tmux.conf                 # → ~/.config/tmux/tmux.conf
│   ├── dotfiles/shell.sh.tmpl         # → ~/.config/dotfiles/shell.sh  (all shell integrations)
│   └── gh-dash/config.yml
├── dot_local/bin/
│   ├── executable_dotfiles            # → ~/.local/bin/dotfiles (day-to-day CLI)
│   └── executable_wsl-open            # → ~/.local/bin/wsl-open (WSL → Windows browser)
├── setup                              # Bootstrap script (curl-able; `--existing` mode)
├── LICENSE                            # MIT
└── README.md
```

### Why the mise step is split in two

chezmoi runs every `run_once_before_*` script **before it writes any files**.
That means `~/.config/mise/config.toml` does not exist yet while the `before`
scripts run. So `30-mise.sh` only installs the mise *binary*, and
`50-mise-tools.sh` (an `after` script) does the actual `mise install` once the
config is on disk. Collapsing these back into one `before` script silently
installs nothing on a fresh machine.

## How tools are installed

The split between layers is deliberate. Edit the right file when adding a tool:

| Layer                                          | What lives here                                                                                       |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **`dot_config/mise/config.toml`**              | Almost everything user-space: `node`, `python`, `uv`, `terraform`, `kubectl`, `helm`, `kustomize`, `jq`, `yq`, `fzf`, `zoxide`, `starship`, `carapace`, `gh`, `gum`, `lazygit`, `delta`, `diffnav`, `pay-respects`. Single source of truth across distros. |
| **System package manager** (apt / pacman+AUR) | System daemons & base toolchain: `git`, `curl`, `build-essential`, `fontconfig`, `vim`, `tree`, `tmux`, `bash-completion`, `net-tools`, `dnsutils`, `redis-tools`, `docker`, `google-cloud-cli` (+ GKE auth plugin), and `wslu` on WSL. |
| **`gh extension`**                             | `dlvhdr/gh-dash`, `dlvhdr/gh-enhance`.                                                                |
| **`run_onchange_*` font script**               | JetBrainsMono Nerd Font from the [ryanoasis/nerd-fonts release](https://github.com/ryanoasis/nerd-fonts/releases). |

Version policy in `mise/config.toml`: infra tools (`terraform`, `kubectl`,
`helm`) are pinned to a `major.minor` line so an unattended major bump can't
break Terraform state compatibility or cause kubectl/helm API skew against live
clusters. Everything else tracks `latest`.

### `f` is pay-respects

`thefuck` is unmaintained and breaks on Python ≥ 3.12, so command correction is
now [`pay-respects`](https://github.com/iffse/pay-respects) (a native Rust
binary from mise — fast start-up, no instant-mode hack needed). The command is now `f`
(was `fuck`; run `f` after a failed command). The setup script removes a leftover `uv tool` thefuck.

### Migrating off Homebrew

Earlier revisions of this repo used Homebrew for `thefuck`, `diffnav`,
`terraform`, `delta` and `gum`. All of those now come from mise/uv, and
`~/.bashrc` no longer runs `brew shellenv` — `brew shellenv` *prepends* to
`PATH`, which silently shadowed the mise-managed versions.

If you have a leftover Linuxbrew install, remove it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/uninstall.sh)"
sudo rm -rf /home/linuxbrew
```

## Adding a tool

In 99% of cases, just add a line to [`dot_config/mise/config.toml`](dot_config/mise/config.toml):

```toml
[tools]
ripgrep = "latest"
```

Then re-apply:

```bash
chezmoi apply       # copies the updated config into ~/.config/mise/
mise install        # installs the new tool
```

If the tool is a system daemon (docker-style) or needs OS integration (shell
completion engine, etc.), add it to
[`.chezmoiscripts/run_onchange_before_10-system-packages.sh.tmpl`](.chezmoiscripts/run_onchange_before_10-system-packages.sh.tmpl)
under the appropriate `{{ if eq .distro "…" }}` branch.

## Adding a distro

`.chezmoi.toml.tmpl` sets `.distro` from `/etc/os-release`. Derivatives are
mapped to their base through `ID_LIKE` (Omarchy / EndeavourOS → `arch`,
Mint / Pop!_OS → `ubuntu`, Kali → `debian`), so those already work. To support
a genuinely new family (e.g. Fedora):

1. In `.chezmoi.toml.tmpl`, add the family to the `ID_LIKE` mapping so
   `.distro` becomes e.g. `fedora`.
2. In `.chezmoiscripts/run_onchange_before_10-system-packages.sh.tmpl`, add an
   `{{ else if eq .distro "fedora" -}}` branch that installs the same base
   packages (git, curl, build tools, fontconfig, vim, tmux, docker, gcloud).
3. In `setup`'s `ensure_prereqs`, add the package manager for curl/git.
4. Add the distro to the CI matrix so the templates render for it.

Everything under `dot_config/mise/config.toml` is already distro-independent.

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every push and
pull request:

- **shellcheck** on `setup`, `dotfiles`, `wsl-open` and the plain scripts.
- **template rendering** for each combination of `isWSL` × `manageBashrc`:
  `chezmoi apply --exclude=scripts` into a temp `$HOME`, `bash -n` on the
  generated `shell.sh`, a git config parse check, and shellcheck on every
  rendered `.tmpl` install script.

It does not install packages or run the scripts for real, so a fresh-machine
run (WSL Ubuntu, Arch) is still worth doing after big changes.

## Highlights

- **Shell**: `bash` with [Starship](https://starship.rs/) prompt (custom
  multi-segment theme with directory / git / gcloud / language segments).
- **Completion**: [carapace](https://carapace.sh/) bridges `zsh` / `fish` /
  `bash` / `inshellisense` completers. With ble.sh the Tab menu shows
  `name : description` for subcommands, flags and values wherever carapace has
  descriptions (terraform, git, kubectl, docker…), and plain columns elsewhere
  (gcloud, files). Single-dash flags list before `--` flags.
- **zsh-style bash** (opt-in, `enableBle`): grey autosuggestions, green/red
  command colouring, a navigable Tab menu — see [Shell features](#shell-features).
- **Editor**: `vim` with sane defaults (relative numbers, 2-space indent,
  persistent undo, system clipboard, `jk` → Esc).
- **Smart cd**: `cd` is a small wrapper: a real path does a normal `cd`;
  anything else is a [`zoxide`](https://github.com/ajeetdsouza/zoxide) fuzzy jump
  that prints where it landed (`Error: Directory not found` on a miss).
- **Fuzzy finder**: `fzf` via `fzf --bash` (Ctrl-R history, Ctrl-T files,
  Alt-C cd). Carapace is sourced afterwards so it still owns tab completion.
- **GitHub UX**: `gh` CLI with `gh-dash` (PR/issue dashboard) and
  `gh-enhance` (PR review TUI bound to `T`).
- **K8s**: `kubectl` + `helm` + `kustomize` (all via mise — no snap needed).
- **Terminal extras**: `pay-respects` (command correction → `f`; also suggests on
  command-not-found),
  `gum` (interactive prompts), `delta` (git diff viewer), `diffnav`
  (git diff TUI), `lazygit`.
- **Modern CLI**: `ls`/`ll`/`la`/`l` are functions around `eza`, `cat` wraps
  `bat` (plain output when piped), `rg` ([ripgrep](https://github.com/BurntSushi/ripgrep))
  is used directly — it is *not* a grep drop-in (recursive, .gitignore-aware,
  different flags), so `grep` is left alone. `fd` is a faster, friendlier
  `find` and also feeds fzf. Use `command ls` / `command cat` for the originals.
- **Git**: modern defaults (histogram diffs, rerere, `push.autoSetupRemote`,
  branch sorting), `co/br/ci/st` aliases, and `gh` as the HTTPS credential helper.
  Shell shortcuts: `g`, `gcm`, `gcam`, `gcad`, `d` (docker), `t` (tmux), `..`,
  `lt` (eza tree), `ff`/`eff` (fzf + bat preview), `open` (xdg-open / Windows browser on WSL).
- **tmux**: portable `~/.config/tmux/tmux.conf` (prefix `Ctrl-Space`, vi copy mode,
  Alt-based window/pane keys, mouse, minimal theme).
- **History**: 100k lines, timestamps, shared across terminals, and `!!`-style
  expansions are shown for editing before they run (`histverify`).
- **Man pages** are coloured through `bat`.
- **Typo fixes**: `terrafrom`, `terrrafrom`, `terrafomr` → `terraform`,
  `conosle` → `console`, `appply` → `apply`, `glcodu` → `gcloud`. Handled when a
  command is not found (not aliases), so they never pollute completion.
- **Python**: `python` + [`uv`](https://docs.astral.sh/uv/) via mise.

## Customization

[`.chezmoi.toml.tmpl`](.chezmoi.toml.tmpl) prompts on first init for:

- `gitName`, `gitEmail` — rendered into `~/.gitconfig` (which also sets
  `git diff` to open in `diffnav` and other output through `delta`).
- `gitPull` — `ff` (fast-forward only, safest; default), `rebase` (replay local
  commits on top of the remote, linear history, rewrites local commits) or `merge`
  (merge commit on divergence, preserves history). Written to `pull.*` in `~/.gitconfig`.
- `manageBashrc` — `no` keeps your own `~/.bashrc`: chezmoi then only
  installs `~/.config/dotfiles/shell.sh` (mise, starship, zoxide, fzf, carapace,
  pay-respects, typo fixes) and appends a one-line hook to your bashrc.
- `enableBle` — `true` installs [ble.sh](https://github.com/akinomyoga/ble.sh)
  (no root, any distro) for zsh-style behaviour in bash; see
  [Shell features](#shell-features). Settings live in `~/.blerc`.
  **Default: `no`.** Switch off on one machine with
  `touch ~/.config/dotfiles/no-ble`.
- `enableGcloudAdc` — when `yes`, the starship prompt displays the email
  from `~/.config/gcloud/application_default_credentials.json`.
  **Default: `no`** to avoid leaking service-account emails in
  screenshots / screencasts / pair-programming sessions.

It also auto-detects:

- `isWSL` — via `WSL_DISTRO_NAME` env or `/proc/sys/fs/binfmt_misc/WSLInterop`.
  When true, `$BROWSER` is `~/.local/bin/wsl-open` (wslview → PowerShell →
  explorer.exe fallbacks) so `gcloud auth login` etc. open in the Windows browser.
- `distro` — `ubuntu` / `debian` / `arch` / `darwin`. Used by the system-
  packages script to pick `apt` vs `pacman+yay` vs Homebrew.

To re-run the prompts:

```bash
chezmoi init        # re-prompts; existing answers can be edited in ~/.config/chezmoi/chezmoi.toml
```

Questions added to the repo later are asked automatically by `dotfiles sync`
(it runs `chezmoi init` when your config lacks a key), so older installs pick up
new options instead of silently skipping them.

## Shell features

**Always on** (any shell, no ble.sh needed):

- `cpwd` copies the current directory, `cpf <file>` a file's contents, using
  `wl-copy` / `xclip` / `xsel` / `pbcopy`, or `clip.exe` on WSL.
- A desktop notification (a Windows balloon on WSL) when a command runs longer
  than `BGNOTIFY_THRESHOLD` seconds (default 30), saying done or failed with the
  exit code. Interactive tools (vim, ssh, less…) are skipped. Disable with
  `touch ~/.config/dotfiles/no-bgnotify`.
- `f` after a failed command suggests a fix ([pay-respects](https://github.com/iffse/pay-respects)).
- `~/.bashrc.local` for machine-only tweaks (sourced last, never synced).

**With ble.sh** (`enableBle`):

| Feature | How it works |
| --- | --- |
| Autosuggestions | Grey text from history as you type; **→** or **End** accepts. History only, so suggestions are never your typo fixes. |
| Syntax colouring | Valid commands green, unknown commands red. |
| Tab menu | First Tab inserts the common prefix, second opens the menu; Tab / Shift-Tab / arrows move, Enter picks. |
| Flag descriptions | Menu rows read `name : description` where carapace provides them. |
| History search | **Up/Down** step through lines containing what you typed; **Ctrl-R** is the fzf history search (Ctrl-T files, Alt-C cd still work). |
| Autopair | `(` `[` `{` `"` `'` insert the closer; typing the closer steps over it. |
| `sudo` toggle | **Alt-S** puts `sudo` in front of the line, or of the last command when the line is empty; again removes it. |
| Copy line | **Ctrl-X c** copies the current command line. |

The fzf `**<Tab>` fuzzy completion is intentionally not enabled: it switches the
Tab menu to a different layout.

## Day-to-day

The `dotfiles` command (installed to `~/.local/bin`) wraps the chezmoi + mise
workflow; run `dotfiles help` for the full list. It has Tab completion with
descriptions through a carapace spec (`dotfiles <Tab>`, `dotfiles add-tool <Tab>`
completes mise tool names). Confirmations are typed `yes`/`no` + Enter; `-y`
accepts every default.

```bash
dotfiles status            # repo ahead/behind, local edits, pending applies, missing tools
dotfiles sync              # pull from the repo, pick files to apply, mise install
dotfiles save              # pick local edits to keep, give a reason, commit + push
dotfiles add-tool ripgrep  # mise use -g + save
dotfiles add-file ~/.foo   # chezmoi add + save
dotfiles doctor            # health check (git, diffnav, SSH, tools, WSL browser)
dotfiles init              # add tools/configs to a machine you already use (pick what)
dotfiles notice off        # silence the weekly update notice (on = bring it back)
dotfiles reset             # undo what the dotfiles set up (asks first)
```

`dotfiles sync` also asks any new config options (see Customization), and
`dotfiles init` → *tools* marks tools you already have from apt/pacman/snap
(`jq@latest (already installed via apt: /usr/bin/jq)`). Picking one installs the
mise version and offers to remove the system copy (default no, and the package
manager asks again).

### Weekly update notice

On Sundays, at most once a day, a new shell checks the repo and prints a single
line if there are updates (`dotfiles: 2 update(s) available — run dotfiles sync`).
It never blocks (3-second network timeout) and is silent when you are up to date.
Turn it off with `dotfiles notice off`, back on with `dotfiles notice on`.

### Backups

Anything `setup`, `dotfiles sync` or `dotfiles init` would overwrite is first
copied to `~/.local/state/dotfiles/backups/<timestamp>/` (kept 30 days). The
very first copy of each file (what the machine had before) is also kept in
`~/.local/state/dotfiles/originals/`.

### Reset

`dotfiles reset` asks for a level and requires typing `reset` (even with `-y`):

- **safe** — restores your original files (or removes ones that did not exist
  before), removes the hook from `~/.bashrc`, `~/.gitconfig.local` and the notice
  state. Keeps `~/.gitconfig`, SSH keys, installed tools and system packages.
- **full** — also uninstalls this repo's mise tools (separate confirmation) and
  removes `~/.config/chezmoi` and the local clone.

It never touches SSH keys, git identity, system packages or Docker. A copy of the
files as they were just before the reset is saved under `backups/pre-reset-*`.

Underlying commands, if you prefer them:

```bash
chezmoi edit ~/.bashrc          # edit a managed file (opens source)
chezmoi diff                    # preview pending changes
chezmoi apply                   # apply changes to $HOME
chezmoi update                  # git pull + apply

mise install                    # install/update everything in mise config
mise use -g <tool>@<ver>        # pin a tool globally
mise ls                         # list installed tools

gh dash                         # open GitHub PR/issue dashboard
```

## VS Code Dev Containers

The repo ships a [`.devcontainer/`](.devcontainer/) folder. Open the repo in VS
Code and **Reopen in Container** to get an Ubuntu 22.04 environment with
chezmoi pre-installed; on container create, `chezmoi init --apply` is run
against the workspace folder so any in-flight edits to dotfiles are tested
immediately.

## GitHub Codespaces

The same `.devcontainer/` config makes this repo Codespaces-ready — every
Codespace you launch (from any repo) will have these dotfiles applied if you
[set this repo as your Codespaces dotfiles source](https://docs.github.com/en/codespaces/setting-your-user-preferences/personalizing-github-codespaces-for-your-account#dotfiles).

## License

[MIT](LICENSE). Use at your own risk — they're opinionated and tuned for me.
