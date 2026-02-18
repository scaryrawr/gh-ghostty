# Copilot Instructions for gh-ghostty

## Project Overview

`gh-ghostty` is a single-file `gh` CLI extension (bash script) that copies the `xterm-ghostty` terminfo entry to a GitHub Codespace so that Ghostty terminal works correctly over SSH.

## Architecture

- **`gh-ghostty`** — The sole executable. A self-contained bash script; no build step required.
- The script is invoked as `gh ghostty` (the `gh` CLI strips the `gh-` prefix).

### Runtime dependencies

| Tool | Role |
|------|------|
| `gh` CLI | Lists codespaces (`gh codespace list`) and SSHs into them (`gh cs ssh`) |
| `infocmp` | Ships with Ghostty on macOS via ncurses; exports the `xterm-ghostty` terminfo |
| `tic` | Available on the codespace (standard Linux); compiles the terminfo |
| `gum` *(optional)* | Prettier interactive picker; falls back to bash `select` |

## Development Guidelines

### Running / testing

No build step. Make the script executable and run it directly:

```sh
chmod +x gh-ghostty
./gh-ghostty
```

### Linting

Use `shellcheck` to lint the script:

```sh
shellcheck gh-ghostty
```

Fix all `shellcheck` warnings before committing. There is no CI yet, but changes should be validated with `shellcheck` locally.

### Code style

- The script must be compatible with **bash 3.2** (the version shipped with macOS). Avoid bash 4+ features such as `mapfile`/`readarray`, associative arrays (`declare -A`), and `**` globbing. Use `while IFS= read -r` loops instead of `mapfile`.
- Use `#!/usr/bin/env bash` shebang and `set -e` at the top.
- Send error messages to stderr (`>&2`) and exit with a non-zero code.
- Prefer `command -v <tool> &>/dev/null` to check for optional dependencies.
- Use arrays for lists of values (e.g., `codespaces=()`).
- Keep the script short and focused; avoid adding external dependencies beyond `gh` and `infocmp`.
- Use `gum` for interactive UI when available, with a `select`-based fallback.
- Pipe data directly between tools rather than using temp files.

### Making changes

- The entire extension is the single file `gh-ghostty` — edit that file.
- Update `README.md` if the usage, prerequisites, or behaviour changes.
- Do not introduce a build system, package manager, or compiled language unless there is a compelling reason.
