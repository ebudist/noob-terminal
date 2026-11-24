# noob-terminal

Just a bunch of my personal terminal setup that I use daily on
my MacBook. I put it here so I won't forget it when I want to reuse it.

Stack: Ghostty, tmux, starship, Neovim, fzf.

The configs are mostly default, with small changes to fit my needs.


## tmux

- `|` and `-` to split, new panes and windows open in the current directory
- vi copy mode that copies to the macOS clipboard
- Mouse on, windows start at 1
- Status bar in tokyonight-moon, cwd with the last 3 dir path, k8s context, and git state

## starship

- Two-line prompt: user, cwd, k8s context, language versions, git
- AWS and gcloud modules off

## Neovim

- LazyVim starter

## fzf

- Opens in a tmux popup at 80% of the window
- `full` style preset, with a colored border on each section
- The list label shows the match count

fzf reads `fzfrc` only when `FZF_DEFAULT_OPTS_FILE` points to it. For fish,
add this line to `config.fish`:

```fish
set -gx FZF_DEFAULT_OPTS_FILE ~/.config/fzf/fzfrc
```
