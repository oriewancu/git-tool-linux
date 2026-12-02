# ARI-DEV Interactive Git Workspace (`gt`)

An interactive, bilingual (English / Bahasa Indonesia), true-color Git TUI (Terminal User Interface) built with Bash and `fzf`, designed for speed, safety, and modern terminal aesthetics (Soft Blue theme with Nerd Font icons).

---

## 🎨 Preview & Screenshot

![ARI-DEV Git Workspace Preview](screenshot.png)

---

## Features

- **Interactive TUI with FZF**: Smooth searching, filtering, and previewing of branches, commits, tags, and remotes.
- **Bilingual Support**: Toggle instantly between **English** and **Bahasa Indonesia** (`--lang en|id` or via the TUI menu).
- **Workspace Dashboard**: Live status of active repository, author config, branch name, upstream sync status, and staged/unstaged changes counter.
- **Stage & Commit**: Interactive multi-file picker with `[STAGED]` / `[UNSTAGED]` status markers, wrapped diff previews, and `CTRL-H` hunk-by-hunk staging. During staging, the UI shows key guidance (`y` stage, `n` skip, `q` finish, `a` stage remaining, `d` skip remaining, `?` help). Supports multiline commit messages in your configured Git editor and optional push.
- **Unstage Changes**: Interactive multi-file picker to unstage selected files or use `CTRL-R` to unstage all files.
- **Push**: Push the active branch, all branches, or all tags; force push the active branch with `--force-with-lease` and confirmation.
- **Git Stash**: Save working-tree changes with an optional message, then select and pop a stash from the interactive menu.
- **Branch Management**: Checkout local/remote branches, create new branches with upstream tracking, and bulk delete local/remote branches safely.
- **Conflict Resolution**: Integrated support for merge conflict resolution tools (`Sublime Merge`, `IntelliJ IDEA`, `Meld`).
- **Visual Diffs**: Branch, folder, and file diffing using `meld` or `delta`.
- **Commit History**: Visual git log with local commit tags (`[L]`), insertions/deletions stats, readable commit details and wrapped file paths, diff inspection, and mixed/hard reset options.
- **Operation Progress**: Animated progress indicators while fetching, pulling, and pushing.
- **Git Author Management**: Easily configure and toggle repository-local vs. global author names and emails.

---

## Prerequisites

Before running `gt`, ensure you have the following dependencies installed:

- **`git`**
- **`fzf`** (fuzzy finder)
- **`gawk`** (GNU Awk)
- **`meld`** (Visual diff & merge tool)
- A **Nerd Font** installed in your terminal emulator (e.g., *JetBrainsMono Nerd Font*) for icons to render correctly.

### Installing Dependencies on Ubuntu / Debian:
```bash
sudo apt update && sudo apt install -y git fzf gawk meld
```

---

## Installation

Clone the repository and run the interactive installer script:

```bash
git clone https://github.com/your-username/git-tool-linux.git
cd git-tool-linux
chmod +x install.sh
./install.sh
```

During installation, you can choose:
1. **Local User Installation (`~/.local/bin/gt`)**: No root/sudo access required. The installer will also check your `$PATH` and optionally update your `.bashrc` or `.zshrc`.
2. **Global System Installation (`/usr/local/bin/gt`)**: Requires `sudo` privileges to install globally for all system users.

---

## Usage

Once installed, simply navigate to any Git repository and run:

```bash
gt
```

### Command-Line Arguments

- Run in a specific language:
  ```bash
  gt --lang id   # Bahasa Indonesia
  gt --lang en   # English
  ```
- View help:
  ```bash
  gt --help
  ```

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

Generated with [Continue](https://continue.dev)  
Co-Authored-By: Continue <noreply@continue.dev>
