# Installation

Mnemon installs three ways. The uv tool install is the recommended path — it is also what `mnemon update` uses to upgrade.

## Requirements

- **Git** — project detection reads `origin` from the git remote; branch detection reads the current checkout
- **uv** (recommended) — [install uv](https://docs.astral.sh/uv/getting-started/installation/) first if you choose Option A
- **Python 3.12+** — only needed for a source install; release binaries and `uv tool install` manage their own interpreter

## Option A — uv tool install (recommended)

```bash
uv tool install mnemonn
```

This puts the `mnemon` executable on your PATH. Verify:

```bash
mnemon --version
```

Upgrade and uninstall:

```bash
uv tool upgrade mnemonn   # or just run: mnemon update --apply
uv tool uninstall mnemonn
```

Try it without installing:

```bash
uvx --from mnemonn mnemon --help
```

## Option B — release binaries

Standalone binaries are published on each [GitHub release](https://github.com/paulushcgcj/mnemon/releases) for Linux and macOS (x86_64, aarch64) and Windows (x86_64).

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/paulushcgcj/mnemon/main/install.sh | bash
```

The script picks the right artifact for your platform, then installs to `/usr/local/bin` (using `sudo` when needed). Without sudo rights it falls back to `~/.local/bin` and reminds you to add it to your PATH.

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/paulushcgcj/mnemon/main/install.ps1 | iex
```

Installs to `%LOCALAPPDATA%\Programs\mnemon` and appends that directory to your user PATH. Restart the terminal afterwards.

> [!NOTE]
> Binary installs do not support `mnemon update --apply`, which shells out to `uv tool upgrade`. When an update is available, download a newer release instead — `mnemon update` prints this guidance.

## Option C — from source

```bash
git clone https://github.com/paulushcgcj/mnemon.git
cd mnemon
uv sync
uv run mnemon --help
```

The project is uv-only: use `uv sync`, `uv run`, and `uv build`. Do not mix in pip or manual virtual environments.

Run the test suite before submitting changes:

```bash
uv run pytest
```

## Configuration

Mnemon configures through environment variables — there are no config files.

| Variable | Default | Purpose |
|---|---|---|
| `MNEMON_DB_PATH` | `~/.agent-memory/mnemon.db` | SQLite database location. Set to `:memory:` for a throwaway in-memory store. |
| `MNEMON_NO_UPDATE_CHECK` | unset | Set to `1` to disable the daily update check entirely. |
| `MNEMON_UPDATE_CACHE_PATH` | `~/.cache/mnemon/update.json` | Where the update-check result is cached for 24 hours. |

Update checks are opt-in by design: they only surface a notice, and upgrading always requires an explicit `mnemon update --apply`.

## Uninstall

```bash
uv tool uninstall mnemonn          # uv install
sudo rm /usr/local/bin/mnemon      # binary install (macOS/Linux)
rm -rf ~/.agent-memory             # optionally remove stored memory
```
