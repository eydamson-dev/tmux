# 🪟 tmux-config

My personal `tmux` configuration, optimized for a high-performance terminal workflow on Linux. This setup focuses on seamless integration with Neovim, efficient pane management, and persistent sessions.

## 🚀 Features

* **TPM Integration:** Automated plugin management.
* **Neovim Synergy:** Optimized for `vim-tmux-navigator` for seamless split switching.
* **True Color Support:** Full 24-bit color and undercurl support for modern terminal emulators.
* **Persistence:** Session saving and restoration across system reboots.
* **Sensible Defaults:** Improved history limits, mouse support, and non-blocking escapes.

## 📦 Installation

This configuration is intended to reside in `~/.config/tmux/`.

### 1. Clone the repository
```bash
git clone git@github.com:eydamson-dev/tmux.git ~/.config/tmux
```

### 2. Launch tmux
Simply run `tmux`. The configuration is set to automatically clone [TPM](https://github.com/tmux-plugins/tpm) and install the listed plugins on its first run.

### 3. Manual Plugin Install (Optional)
If plugins don't load automatically, press:
`Prefix` + `I` (Capital I for Install)

## ⌨️ Essential Keybindings

The default **Prefix** is `Ctrl + b`.

| Action | Keybinding |
| :--- | :--- |
| **Split Vertical** | `Prefix + |` |
| **Split Horizontal** | `Prefix + -` |
| **Smart Navigation** | `Ctrl + h/j/k/l` (Shared with Neovim) |
| **Resize Pane** | `Prefix + H/J/K/L` |
| **Toggle Zoom** | `Prefix + z` |
| **Reload Config** | `Prefix + r` |

## 🔌 Plugins

* [tpm](https://github.com/tmux-plugins/tpm) - The package manager for tmux.
* [tmux-sensible](https://github.com/tmux-plugins/tmux-sensible) - Standard baseline settings.
* [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect) - Persist environments.
* [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) - Move between panes and Neovim splits.
* **Wildcard:** [tmux-sessionx](https://github.com/omerxx/tmux-sessionx) - A fuzzy session switcher (requires `fzf`).

## 🛠️ Requirements

* **tmux** 3.2+
* **Nerd Fonts** (Recommended for status bar icons)
* **fzf** (For advanced session switching)

---

Would you like me to generate a `.gitignore` specifically for this repo to ensure your local plugin state doesn't get pushed?
