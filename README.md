# gh-ghostty

A `gh` CLI extension that copies the `xterm-ghostty` terminfo to a GitHub Codespace, so your Ghostty terminal works correctly over SSH.

## Prerequisites

- [gh CLI](https://cli.github.com/) with Codespaces access
- [Ghostty](https://ghostty.org/) (provides `infocmp` with `xterm-ghostty` support on macOS via ncurses)
- `tic` available on the codespace (standard on Linux)
- [fzf](https://github.com/junegunn/fzf) *(optional)* — used as the interactive codespace picker if available
- [gum](https://github.com/charmbracelet/gum) *(optional)* — used as the interactive codespace picker if `fzf` is not available

## Installation

```sh
gh extension install scaryrawr/gh-ghostty
```

## Usage

```sh
gh ghostty
```

The extension will:

1. Fetch your available Codespaces
2. Prompt you to select one
3. Copy the `xterm-ghostty` terminfo to that Codespace via SSH

This is equivalent to running:

```sh
infocmp -x xterm-ghostty | gh cs ssh -c <codespace-name> -- tic -x -
```
