# Hyprland Keybinding Manager

> A secure, professional-grade GTK4 GUI application for managing Hyprland keybindings with real-time conflict detection and automatic backup system.

[![Version](https://img.shields.io/badge/version-1.4.3-blue.svg)](https://github.com/tidynest/hypr-keybind-manager/releases)
[![Rust](https://img.shields.io/badge/rust-1.83+-orange.svg)](https://www.rust-lang.org/)
[![GTK4](https://img.shields.io/badge/GTK-4.0-blue.svg)](https://www.gtk.org/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-218%20passing-brightgreen.svg)](#testing)

---

## Table of Contents

- [Overview](#overview)
  - [Key Features](#key-features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
  - [High-Level Overview](#high-level-overview)
  - [Security Architecture](#security-architecture)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Building from Source](#building-from-source)
  - [Distribution Packages](#distribution-packages)
- [Usage](#usage)
  - [Quick Start](#quick-start)
  - [Command-Line Interface](#command-line-interface)
  - [Workflow](#workflow)
- [Features in Detail](#features-in-detail)
  - [Conflict Detection](#conflict-detection)
  - [Security Validation](#security-validation)
  - [Backup System](#backup-system)
- [Development](#development)
  - [Project Structure](#project-structure)
  - [Testing](#testing)
  - [Code Quality Standards](#code-quality-standards)
- [Technical Highlights](#technical-highlights)
  - [Design Patterns Demonstrated](#design-patterns-demonstrated)
  - [Performance Optimisations](#performance-optimisations)
  - [Security Considerations](#security-considerations)
  - [Modern Rust Practices](#modern-rust-practices)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Contact](#contact)
- [Project Stats](#project-stats)

---

## Overview

**Hyprland Keybinding Manager** [*hypr-keybind-manager*] is a desktop application that provides a graphical interface for managing [Hyprland](https://hypr.land/) keybindings. Built with [Rust](https://www.rust-lang.org/) and [GTK4](https://www.gtk.org/), it offers a robust, secure, and user-friendly way to create, edit, and organise your keybindings while preventing conflicts and protecting against malicious configurations.

### Key Features

- **Full [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) Operations**: Create, read, update, and delete keybindings through an intuitive GUI
- **In-Place Config Editing**: Only the changed lines are rewritten. `$mainMod`, comments, indentation, ordering and `source =` files stay as you wrote them
- **Both Config Languages**: `hyprland.conf` (hyprlang) and `hyprland.lua` (Hyprland 0.55+). Lua configs are run in a sandboxed child process to find every bind, including ones built in loops; hand-written `hl.bind` lines are editable
- **Complete Hyprland Syntax**: Every bind flag (`bindd`, `bindel`, `bindnt`, ...), `bindd` descriptions, submaps and sourced files
- **Real-Time Conflict Detection**: Instantly identifies duplicate key combinations per submap with [O(1)](https://en.wikipedia.org/wiki/Time_complexity#Constant_time) performance
- **Checks Before Every Save**: Refuses binds whose text Hyprland would misread and commands rated critical, and writes Lua arguments back as plain data. `exec` bindings can be sandboxed with Bubblewrap
- **Automatic Backup System**: Every change creates timestamped backups with [atomic write operations](https://en.wikipedia.org/wiki/Atomicity_(database_systems))
- **Search & Filter**: Real-time search across key combinations, dispatchers, and arguments with persistent filtering
- **Keyboard Navigation**: Arrows move, Enter edits, Delete deletes, Ctrl+N adds, Ctrl+F searches, Escape closes dialogs
- **Key Recording**: A record button fills the key combination from an actual key press
- **Modern GTK4 UI**: Clean, responsive interface with the intention of following [GNOME HIG](https://developer.gnome.org/hig/) guidelines

This project is likely to be enhanced and further developed in the near future.

---

## Screenshots

> The screenshots below follow the typical user workflow, from launching the application to performing various operations.

### 1. Main Interface

![Main Window](docs/screenshots/main-window.png)  
*Searchable keybinding list (left), details panel (right), Add, Backups and Apply in the header bar. Rows whose key combination is bound more than once are highlighted, and the footer counts them*

---

### 2. Search & Filter

![Search Bar Active](docs/screenshots/search-bar-active.png)  
*Search bar filters keybindings in real-time as you type*

---

### 3. Adding a New Keybinding

**Step 1:** Click "Add" in the header bar or press Ctrl+N

![Add Dialog](docs/screenshots/add-dialog.png)  
*Type the key combination or click the record button and press the keys. Pick the dispatcher from a searchable list, add an optional description (saved as `bindd`) and choose the bind type*  

![Validation Error](docs/screenshots/validation-error.png)  
*Empty or invalid values are refused before anything is written; the security layers check commands on save*

---

### 4. Editing an Existing Keybinding

**Step 1:** Select a keybinding from the list

![Right Panel - Selected Keybinding](docs/screenshots/right-panel-selected.png)  
*Right panel shows full details and activates Edit/Delete buttons when a binding is selected*

**Step 2:** Press Enter, double-click the row, or click "Edit"

![Edit Dialog](docs/screenshots/edit-dialog.png)  
*The dialog says at once whether the combination is free and offers free alternatives when it is not*

---

### 5. Deleting a Keybinding

**Step 1:** Select a keybinding (same as Edit workflow above)

**Step 2:** Press Delete or click "Delete"

![Delete Dialog](docs/screenshots/delete-dialog.png)  
*Confirmation dialog shows binding details before deletion*

---

### 6. Conflict Detection & Resolution

![Conflict Detection Banner](docs/screenshots/conflict-banner.png)  
*Automatic conflict detection displays warning banner when duplicate key combinations exist*

![Resolve Conflicts Button](docs/screenshots/resolve-button.png)  
*Click the "Resolve Conflict(s)" button on the right side of the warning banner to open the resolution dialog*

![Resolve Conflicts Dialog](docs/screenshots/resolve-conflicts.png)  
*One-click resolution: choose which conflicting bindings to keep or delete*

---

### 7. Backup Management

![Manage Backups](docs/screenshots/manage-backups.png)  
*View all automatic backups with timestamps, restore previous versions, or delete old backups. A restore can be undone with Ctrl+Z*

---

### 8. Import/Export & Menu Options

![Menu Options](docs/screenshots/menu-options.png)  
*Access Export, Import, and Quit from the menu button*

![Import Modes](docs/screenshots/import-dialog.png)  
*After choosing a file: "Merge" adds bindings that are not there yet, "Replace" swaps the whole set. Either can be undone*

---

### 9. Lua Configs

![Lua config](docs/screenshots/lua-config.png)  
*A `hyprland.lua` config: binds written as single `hl.bind(...)` lines are rewritten in place, binds created by loops or Lua functions are changed through overrides appended to the file, and the details panel shows the exact `hl.bind` line*

---

## Architecture

### High-Level Overview

```mermaid
graph TB
    User[User Interface<br/>GTK4 Components]
    Controller[Controller<br/>MVC Mediator]
    ConfigMgr[ConfigManager<br/>File I/O + Backups]
    Parser[Parser<br/>Nom Combinators]
    Conflict[ConflictDetector<br/>HashMap O1]
    Validator[Security Validator<br/>4 Layers]

    User -->|User Actions| Controller
    Controller -->|Load/Save| ConfigMgr
    ConfigMgr -->|Parse| Parser
    Parser -->|Keybindings| Controller
    Controller -->|Detect| Conflict
    Controller -->|Validate| Validator
    Validator -->|Block/Warn| Controller
    Controller -->|Update UI| User

    style User fill:#e1f5ff,color:#000
    style Controller fill:#fff4e1,color:#000
    style Validator fill:#ffe1e1,color:#000
```

<details>
<summary>ASCII Fallback Diagram</summary>

```
┌──────────────────────────────────────────────────────────┐
│                  User Interface (GTK4)                   │
│----------------------------------------------------------│
│   ┌──────────────┐  ┌───────────────┐  ┌─────────────┐   │
│   │ Keybind List │  │ Details Panel │  │ Edit Dialog │   │
│   └──────────────┘  └───────────────┘  └─────────────┘   │
└─────────────────────────────┬────────────────────────────┘
                              │
                              ↓
                 ┌──────────────────────────┐
                 │      Controller (MVC)    │
                 │--------------------------│
                 │  - load_keybindings()    │
                 │  - filter_keybindings()  │
                 │  - delete_keybinding()   │
                 └───────┬──────────┬───────┘
                         │          │
           ┌─────────────┘          └───────────────┐
           ↓                                        ↓
 ┌────────────────────┐                  ┌────────────────────┐
 │   ConfigManager    │                  │   ConflictDetect   │ 
 │--------------------│                  │--------------------│
 │  - read_config()   │                  │  - HashMap O(1)    │
 │  - write_backup()  │                  │  - find_conflicts  │
 │  - atomic_write()  │                  └────────────────────┘
 └─────────┬──────────┘
           │
           ↓
┌──────────────────────┐
│  Security Checks     │
│----------------------│
│  Danger detection    │
│  Format guards       │
└──────────────────────┘
```
</details>

### Security Architecture

Every binding you add, edit or import is checked before it is written:

```mermaid
graph LR
    Input[Binding from the dialog<br/>or an imported file] --> D[Danger detection<br/>add, edit, import]
    D -->|critical| Reject[❌ Refused]
    D --> F[Format guards<br/>every write]
    F -->|would be misread| Reject
    F --> T[Backup + atomic write]
    T --> Accept[✅ Saved]

    D -.->|Refuses| Danger[rm -rf /, dd to a disk,<br/>fork bombs]
    F -.->|Refuses| Format[Line breaks in any field,<br/>commas before the arguments]
    F -.->|Rewrites| Lua[Lua arguments as plain data,<br/>hash signs doubled]

    style D fill:#fff4e1,color:#000
    style F fill:#ffe1e1,color:#000
    style T fill:#e1ffe1,color:#000
    style Accept fill:#d4f1d4,color:#000
    style Reject fill:#ffd4d4,color:#000
```

The edit dialog can also wrap an `exec` binding in Bubblewrap, with no network access and read-only system directories. The whole command line runs inside it.

For detailed security information, see [SECURITY.md](SECURITY.md).

---

## Installation

### Prerequisites

- **GTK4 4.0+** libraries (runtime dependency)
- **Hyprland** [Wayland](https://wayland.freedesktop.org/) compositor (for runtime use)
- **Rust 1.83+** (with [Cargo](https://doc.rust-lang.org/cargo/)) - only required for building from source

### Installation Methods

#### Method 1: Pre-built Binaries (Recommended)

Download the latest release binary for your architecture:

```bash
# Download the latest x86_64 release
wget https://github.com/tidynest/hypr-keybind-manager/releases/latest/download/hypr-keybind-manager-x86_64-linux.tar.gz

# Extract the binary
tar -xzf hypr-keybind-manager-x86_64-linux.tar.gz

# Install to user bin directory (no sudo required)
mkdir -p ~/.local/bin
mv hypr-keybind-manager ~/.local/bin/

# Ensure ~/.local/bin is in your PATH (add to ~/.bashrc or ~/.zshrc if not present)
export PATH="$HOME/.local/bin:$PATH"
```

**Available architectures:**
- `x86_64-linux` - 64-bit Intel/AMD processors
- `aarch64-linux` - 64-bit ARM processors

#### Method 2: Installation Script (Arch Linux)

Automated installation using the provided script:

```bash
# Clone the repository
git clone https://github.com/tidynest/hypr-keybind-manager.git
cd hypr-keybind-manager

# Run the installation script
./install.sh
```

The script will:
- Build the release binary using Cargo
- Install to `~/.local/bin/` (no sudo required)
- Check if `~/.local/bin` is in your PATH
- Print instructions for adding a Hyprland keybinding

#### Method 3: AUR Package (Arch Linux)

Install from the Arch User Repository:

```bash
# Using your preferred AUR helper (e.g., yay, paru)
yay -S hypr-keybind-manager

# Or build manually
git clone https://aur.archlinux.org/hypr-keybind-manager.git
cd hypr-keybind-manager
makepkg -si
```

**Note:** If the AUR package is not yet available, use the installation script or build from source.

#### Method 4: Building from Source

For development or if pre-built binaries aren't available for your system:

```bash
# Clone the repository
git clone https://github.com/tidynest/hypr-keybind-manager.git
cd hypr-keybind-manager

# Install GTK4 development libraries (required for building)
# Arch Linux:
sudo pacman -S gtk4

# Ubuntu/Debian:
sudo apt install libgtk-4-dev pkg-config

# Fedora:
sudo dnf install gtk4-devel

# Build release binary
cargo build --release

# Install to user bin directory
mkdir -p ~/.local/bin
cp target/release/hypr-keybind-manager ~/.local/bin/

# Or install system-wide (requires sudo)
sudo cp target/release/hypr-keybind-manager /usr/local/bin/
```

### Adding a Hyprland Keybinding

After installation, add a keybinding to launch the application:

```bash
# Open your Hyprland config with your text editor
$EDITOR ~/.config/hypr/hyprland.conf

# Add this line in the keybindings section:
bind = SUPER, M, exec, hypr-keybind-manager gui

# Reload Hyprland to apply
hyprctl reload
```

Now press `SUPER+M` to launch the keybinding manager.

### Development Workflow

The project includes automatic output filtering for clean terminal logging:

```bash
# Run during development (GTK warnings automatically filtered)
cargo run -- gui -c /tmp/hyprland-test.conf

# User action logs appear in real-time with emoji indicators:
→ Launching GUI...
👆 Selected: SUPER+SHIFT+W
✏️  Edit button clicked for: SUPER+SHIFT+W
✅ Keybinding updated successfully
```

The `.cargo/config.toml` configures a custom runner that:
- Filters GTK warnings (`Gtk-WARNING`, `GtkGizmo`, `Unknown key`)
- Preserves application logs (`eprintln!` with emoji indicators)
- Removes blank lines for cleaner output
- Uses `grep --line-buffered` for real-time log display

All user actions are logged to stderr for debugging and visibility.

---

## Usage

### Quick Start

```bash
# Launch GUI with default Hyprland config
# (~/.config/hypr/hyprland.conf, or hyprland.lua when only that exists)
hypr-keybind-manager gui

# Use specific config file
hypr-keybind-manager gui -c ~/.config/hypr/hyprland.conf

# Check for conflicts (CLI - no GUI)
hypr-keybind-manager check

# List all keybindings (CLI - no GUI)
hypr-keybind-manager list

# Same, as JSON for scripts
hypr-keybind-manager list --json

# Test with sample config (won't modify your real config)
hypr-keybind-manager gui -c /tmp/test-hyprland.conf
```

### Command-Line Interface

```bash
hypr-keybind-manager <COMMAND>

Commands:
  check       Check for keybinding conflicts
  list        List all keybindings
  gui         Launch GUI overlay
  help        Print this message or the help of the given subcommand(s)

Global Options:
  -h, --help     Print help
  -V, --version  Print version

Subcommand Options (available on check, list, and gui):
  -c, --config <FILE>  Path to Hyprland config file
                       [default: ~/.config/hypr/hyprland.lua, or
                       hyprland.conf when there is no hyprland.lua]

List Options:
      --json           Print the bindings as JSON instead of a table
```

`check` exits with status 1 when conflicts exist, so it works as a pre-commit or CI gate for a dotfiles repository. Both commands follow `source =` lines in hyprlang configs and `require` in Lua configs.

### Workflow

1. **Launch the application**: Opens your Hyprland config
2. **Browse bindings**: Use search or scroll through the list
3. **Make changes**:
   - **Edit a binding**: Select, then press Enter, double-click, or click "Edit". Change fields, Save
   - **Add new binding**: Click "Add" in the header bar or press Ctrl+N. Click the record button and press the keys, or type `SUPER+SHIFT+M`. Pick a dispatcher from the searchable list. Save
   - **Delete binding**: Select, then press Delete or click "Delete". Confirm
   - Rows whose key combination is bound more than once are highlighted; the footer shows counts
4. **Apply to Hyprland**: Click "Apply to Hyprland" (header bar) or press Ctrl+R. A status line reports the reload time, or a dialog shows what `hyprctl` complained about
5. **Export/Import keybindings**:
   - **Export**: Menu → Export... → Choose file location → Saves all keybindings
   - **Import**: Menu → Import... → Select file → Choose Merge or Replace
6. **Manage backups**: Click "Backups" in the header bar → Restore or delete backups. A restore can be undone with Ctrl+Z

**Notes**:
- Changes are written to the config file at once, editing only the lines that changed. Comments, `$variables`, indentation and ordering are kept. Bindings that live in a `source =` file are edited in that file
- All changes are automatically backed up to `~/.config/hypr/backups/` with timestamps (sourced files get a `backups/` directory next to them)
- The UI automatically refreshes when the config file is modified externally, and says so in the status line. Undo history is cleared then
- If the default config file does not exist, the application asks for one instead of failing
- With a Lua config, binds that come from code (a loop, a Lua function) show an italic dispatcher and the details panel says where they come from. Editing or deleting one appends an override to the end of the file instead of touching the code

---

## Features in Detail

### Conflict Detection

The application uses a **[HashMap](https://doc.rust-lang.org/std/collections/struct.HashMap.html)-based conflict detector** with [O(1)](https://en.wikipedia.org/wiki/Time_complexity#Constant_time) average-case lookup performance:

- **Algorithm**: `HashMap<(Option<Submap>, KeyCombo), Vec<Keybinding>>`
- **Normalisation**: Modifiers are sorted (SUPER first) and key names compare case-insensitively, as Hyprland resolves keysyms
- **Submaps**: The same combination in different submaps is not a conflict; `escape` inside a resize submap does not clash with a global `escape`
- **Real-Time**: Conflicts detected instantly as you type
- **Grouping**: All conflicting bindings displayed together

**Example**: If both `SUPER+K` and `SUPER+K` exist, the warning banner shows both with their actions and the rows are highlighted in the list.

### Security Validation

**Danger detection** (`config/danger/`, called from `ui/controller.rs`)
- Runs on the command of every `exec` and `execr` binding you add, edit or import
- Regex pattern matching for critical commands (`rm -rf /`, `dd if=/dev/zero of=/dev/sda`, fork bombs) refuses the binding; an import with one stops before anything is written
- HashSet lookup for dangerous executables (`sudo`, `chmod 777`, `mkfs`), context-aware analysis and [Shannon entropy](https://en.wikipedia.org/wiki/Entropy_(information_theory)) detection for base64/hex payloads (thresholds: 4.0 bits for base64, 3.0 bits for hex) rate a command without blocking it. The GUI does not show those ratings yet

**Format guards** (`core/types.rs`, `core/lua_config.rs`)
- In `hyprland.conf`, a line break in any field or a comma before the arguments would make Hyprland read another directive or another dispatcher, so the binding is refused; `#` is written as `##`
- In `hyprland.lua`, strings are written as escaped literals, and dispatcher arguments are evaluated with no globals and written back from the resulting values, so typed text never becomes code

**Injection checks for IPC** (`core/validator.rs`)
- Dispatcher whitelist, shell metacharacter detection, argument length limit and key name validation for binds sent over Hyprland's socket. Config writes do not use them, because ordinary binds contain `"`, `|` or dispatchers outside the list

### Backup System

**Automatic Backups**:
- Created before every write operation
- Timestamped: `hyprland.conf.YYYY-MM-DD_HHMMSS`
- Stored in `~/.config/hypr/backups/`, with the same permissions as the config
- No user intervention required

**Atomic Writes**:
- Uses `atomic-write-file` crate (temp file + OS rename)
- Guarantees: Either old file intact OR new file complete
- Never corrupts config file, even on power loss

**Backup Management UI**:
- View the backups of the open config with formatted timestamps; backups of other files in the same directory and symlinks are not listed
- Restore any backup with one click, and undo the restore with Ctrl+Z
- Delete old backups to save space
- Safety backup created before restore

**Lua Configs** (`hyprland.lua`, Hyprland 0.55+):
- The config is executed in an embedded Lua 5.5 with a recording stand-in for the `hl` API, so every `hl.bind` call is captured with the file and line it came from, whatever code produced it
- The sandbox has no `io`, no `load`, no `os.execute`, a memory limit, an instruction limit, and `require` limited to files inside the config directory
- The file runs in a separate copy of the program that is stopped after 2 seconds and may use at most 512 MiB, so a config that loops forever or fills memory, your own or an imported one, ends in an error message instead of freezing the app
- A bind whose line is a single `hl.bind(...)` statement with a dispatcher action is rewritten in place; a `mainMod .. " + Q"` key expression is kept when the new keys start with the same value
- A bind that comes from code (a loop, a Lua function, a larger statement, or an option the editor cannot write back) is changed by an override: `hl.unbind("<keys>")` and, for an edit, the replacement `hl.bind(...)` are appended to the end of the main file. Hyprland runs the file top to bottom, so the override wins and your loop stays as it is. The list marks such binds and the details panel says where they come from
- New binds are appended at the end of the main file under a `-- Keybindings added by hypr-keybind-manager` header; new binds inside a submap are refused, add those inside `hl.define_submap` yourself
- Dispatcher names are `hl.dsp` paths (`window.close`, `focus`, ...); `exec` and `execr` stand for `exec_cmd` and `exec_raw`. Arguments are shown and edited as Lua literals such as `{ direction = "left" }`. On save they are evaluated as data and written back from the resulting values, so `os and os.execute("...") or 1` is saved as `1`

**In-Place Writes** (hyprlang):
- The current file and every file it sources are scanned line by line
- A binding that changed has its line replaced; a deleted binding has its line removed; a new binding goes after the last bind line of its submap
- Everything else, including comments, `$variables`, indentation and `source =` lines, is copied through untouched
- When the modifiers or arguments of a rewritten line equal a variable's value, the `$name` form is written back

### Export/Import System

**Export Functionality**:
- Saves all current keybindings to a standalone `.conf` file
- Preserves exact Hyprland syntax (`bind = MODS, KEY, dispatcher, args`)
- **Standalone means**: The exported file is completely independent—not tied to backups or the original config location
- Shareable across systems or users

**Common Use Cases**:
- **Sharing**: Send your keybindings to friends or community
- **Migration**: Moving to a new system or fresh Hyprland install
- **Version Control**: Track keybinding changes in git
- **Testing**: Experiment with different keybinding schemes
- **Templates**: Create reusable keybinding sets for different workflows

The chosen file is read in the background, so the window stays usable while a Lua file runs. A Lua file that takes longer than 2 seconds is stopped and the import is refused.

**Import Modes** (asked after the file is chosen; Merge is the default):
- **Replace Mode**: Deletes all existing keybindings and replaces with imported ones
  - Use case: Completely switching to a new keybinding scheme
  - Undo reverts the import
- **Merge Mode**: Keeps existing keybindings, adds imported ones
  - Skips duplicates (same key combo in the same submap already exists)
  - Use case: Adding keybindings from multiple sources
  - Safe for incremental config building

**Conflict Handling**:
- Conflicts detected immediately after import
- Warning banner shows all duplicates
- User can resolve via Edit/Delete before applying to Hyprland

### Live Hyprland Integration

**Apply to Hyprland Button** (Header):
- Sends `reload` to Hyprland's control socket, the same thing `hyprctl reload` does, without needing `hyprctl` on the PATH
- Reloads Hyprland configuration instantly (no compositor restart)
- Changes take effect immediately in Hyprland
- The status line shows the reload time; a non-zero `hyprctl` exit opens a dialog with its output

**When to Use**:
- After making changes in the GUI (edit/add/delete)
- After importing keybindings
- After restoring from a backup
- **Note**: Changes are saved to config file immediately, but Hyprland only sees them after clicking "Apply to Hyprland"

### Live File Monitoring

**Automatic UI Refresh**:
- Uses Linux [inotify](https://man7.org/linux/man-pages/man7/inotify.7.html) to watch config file for modifications
- Zero CPU overhead when file unchanged
- Instant UI update when file modified externally (by editor, script, etc.)
- Prevents conflicts between GUI edits and manual edits

**How It Works**:
- Background file watcher (non-blocking)
- Detects `MODIFY` events on the config file
- Reloads and reparses the entire config
- Updates all UI panels (keybind list, details, conflicts) and shows a status line; undo history is cleared because the snapshots no longer match the file

**Use Case**:
- Edit config in your text editor while GUI is open
- Run scripts that modify `hyprland.conf`
- GUI always shows current state of the file

---

## Development

### Project Structure

```
hypr-keybind-manager/
├── README.md                                   # Project overview and documentation hub (1098 lines)
├── LICENSE                                     # Apache 2.0 license (201 lines)
├── CONTRIBUTING.md                             # Contribution guidelines (309 lines)
├── SECURITY.md                                 # Security policy and threat model (515 lines)
├── CHANGELOG.md                                # Release history (123 lines)
├── CONTRIBUTORS.md                             # Contributor recognition (15 lines)
├── Cargo.toml                                  # Rust dependencies and metadata (60 lines)
├── clippy.toml                                 # Lets tests use unwrap, expect and panic (5 lines)
├── PKGBUILD                                    # Arch Linux package build script (42 lines)
├── install.sh                                  # Installation script for manual builds (96 lines)
├── .cargo/                                     # Project-specific cargo configuration
│   ├── config.toml                             # Custom runner for filtered output (7 lines)
│   └── runner.sh                               # Output filter script (9 lines)
├── .github/                                    # GitHub configuration
│   ├── dependabot.yml                          # Monthly updates for the pinned actions (9 lines)
│   └── workflows/                              # CI workflows
│       └── release.yml                         # Tagged release build, actions pinned by SHA (55 lines)
├── scripts/                                    # Development and release scripts
│   ├── sync-version.sh                         # Sync version numbers across docs (37 lines)
│   ├── tag-release.sh                          # Automated release tagging (98 lines)
│   └── test-escape-key.sh                      # Escape key implementation verification (109 lines)
├── docs/                                       # Technical documentation
│   ├── ARCHITECTURE.md                         # System design and data flow (846 lines)
│   ├── DESIGN_DECISIONS.md                     # Rationale for architectural choices (1161 lines)
│   ├── ENTROPY_DETECTION.md                    # Shannon entropy deep-dive (945 lines)
│   ├── GTK_INSPECTOR_GUIDE.md                  # GTK debugging guide (215 lines)
│   └── screenshots/                            # Application screenshots (14 images, ~1.5 MB)
│       ├── main-window.png                     # Main interface overview
│       ├── search-bar-active.png               # Search functionality in action
│       ├── add-dialog.png                      # Add keybinding dialog
│       ├── validation-error.png                # Validation error example
│       ├── right-panel-selected.png            # Selected keybinding details panel
│       ├── edit-dialog.png                     # Edit keybinding dialog
│       ├── delete-dialog.png                   # Delete confirmation dialog
│       ├── conflict-banner.png                 # Conflict detection warning
│       ├── resolve-button.png                  # Resolve Conflicts button close-up
│       ├── resolve-conflicts.png               # Conflict resolution dialog
│       ├── manage-backups.png                  # Backup management dialog
│       ├── menu-options.png                    # Menu with Export/Import/Quit
│       ├── import-dialog.png                   # Import with Merge/Replace modes
│       └── lua-config.png                      # Lua config with read-only binds
├── test-data/                                  # Test configuration files
│   ├── hyprland-test.conf                      # Safe test config (22 lines)
│   └── backups/                                # Test backup files
├── test-file-watcher.sh                        # File watcher test script (315 lines)
├── test-sync-version.sh                        # Version sync test script (340 lines)
├── test-tag-release.sh                         # Release automation test script (436 lines)
├── tests/                                      # Integration tests
│   └── hostile_lua.rs                          # Lua files read through the app binary (273 lines)
└── src/                                        # Source code (~14,525 lines total)
    ├── bin/                                    # Binary utilities
    │   ├── measure_entropy.rs                  # Entropy measurement tool (57 lines)
    │   └── test_manual.rs                      # Manual testing utility (86 lines)
    ├── main.rs                                 # CLI entry point (302 lines)
    ├── lib.rs                                  # Library root (100 lines)
    ├── config/                                 # Config file I/O (~4,852 lines)
    │   ├── mod.rs                              # ConfigManager (reads/writes with backups) (810 lines)
    │   ├── error.rs                            # ConfigError types (62 lines)
    │   ├── transaction.rs                      # Atomic write transactions (352 lines)
    │   ├── validator.rs                        # Config validation (Layer 3) (296 lines)
    │   ├── danger/                             # Dangerous command detection (Layer 2) (~1727 lines)
    │   │   ├── mod.rs                          # DangerDetector core (413 lines)
    │   │   ├── types.rs                        # DangerLevel, DangerAssessment (41 lines)
    │   │   ├── patterns.rs                     # Pattern builders (187 lines)
    │   │   ├── entropy.rs                      # Shannon entropy detection (291 lines)
    │   │   └── tests/                          # Modular test suite (795 lines)
    │   └── tests/                              # Config tests (1,605 lines)
    │       ├── mod.rs                          # Test module organisation (29 lines)
    │       ├── config_manager_tests.rs         # ConfigManager tests (693 lines)
    │       ├── transaction_tests.rs            # Transaction tests (733 lines)
    │       └── validator_tests.rs              # Validator unit tests (150 lines)
    ├── core/                                   # Business logic (~3,405 lines)
    │   ├── types.rs                            # Keybinding, KeyCombo, Modifier, BindType (406 lines)
    │   ├── lua_config.rs                       # Lua config: sandboxed run, line rewriting (724 lines)
    │   ├── lua_child.rs                        # Runs Lua files in a child process with limits (194 lines)
    │   ├── lua_prelude.lua                     # Recording hl stub and sandbox environment (151 lines)
    │   ├── lua_literal.lua                     # Renders Lua values as one-line source (46 lines)
    │   ├── parser.rs                           # Parse Hyprland config syntax (nom) (438 lines)
    │   ├── conflict.rs                         # ConflictDetector engine (HashMap) (109 lines)
    │   ├── validator.rs                        # Injection prevention (Layer 1) (186 lines)
    │   ├── sandbox.rs                          # Bubblewrap sandbox helpers (67 lines)
    │   ├── mod.rs                              # Core module exports (44 lines)
    │   └── tests/                              # Core tests (extracted) (1040 lines)
    │       ├── mod.rs                          # Test module organisation (36 lines)
    │       ├── lua_config_tests.rs             # Lua config tests (375 lines)
    │       ├── conflict_tests.rs               # Conflict detection tests (149 lines)
    │       ├── parser_tests.rs                 # Parser tests (163 lines)
    │       ├── validator_tests.rs              # Validation tests (167 lines)
    │       ├── types_tests.rs                  # Type system tests (82 lines)
    │       └── sandbox_tests.rs                # Sandbox wrap/unwrap tests (68 lines)
    ├── ui/                                     # GTK4 GUI (MVC pattern) (~5,284 lines)
    │   ├── app.rs                              # Main window coordination (299 lines)
    │   ├── actions.rs                          # GTK action setup + undo/redo wiring (368 lines)
    │   ├── builders/                           # UI builder modules (503 lines total)
    │   │   ├── mod.rs                          # Module exports (30 lines)
    │   │   ├── header.rs                       # Header bar with undo/redo buttons (92 lines)
    │   │   ├── layout.rs                       # Main layout construction (135 lines)
    │   │   └── handlers.rs                     # Event handler wiring (246 lines)
    │   ├── controller.rs                       # MVC Controller (mediates Model ↔ View) (892 lines)
    │   ├── file_watcher.rs                     # Live config file monitoring (77 lines)
    │   ├── style.css                           # GTK CSS styling (165 lines)
    │   ├── mod.rs                              # UI module exports (45 lines)
    │   ├── components/                         # Reusable UI widgets (2,265 lines)
    │   │   ├── keybind_list.rs                 # Scrollable list (303 lines)
    │   │   ├── search_bar.rs                   # Real-time search (73 lines)
    │   │   ├── conflict_panel.rs               # Warning banner (245 lines)
    │   │   ├── conflict_resolution_dialog.rs   # Conflict resolver with Escape support (175 lines)
    │   │   ├── details_panel.rs                # Shows selected binding (302 lines)
    │   │   ├── status_banner.rs                # Self-hiding status line (95 lines)
    │   │   ├── edit_dialog.rs                  # Edit/Add dialog with key recording, sandbox toggle (689 lines)
    │   │   ├── backup_dialog.rs                # Backup management with Escape support (340 lines)
    │   │   └── mod.rs                          # Component exports (43 lines)
    │   └── tests/                              # UI component tests (extracted) (670 lines)
    │       ├── mod.rs                          # Test module organisation (27 lines)
    │       ├── backup_dialog_tests.rs          # Backup dialog tests (82 lines)
    │       ├── controller_tests.rs             # Controller + undo/redo tests (520 lines)
    │       └── layout_tests.rs                 # Layout tests (41 lines)
    └── ipc/                                    # Hyprland IPC integration (~439 lines)
        ├── mod.rs                              # HyprlandClient (add/remove/reload bindings) (197 lines)
        └── tests/                              # IPC tests (extracted) (242 lines)
            └── mod.rs                          # IPC integration tests (242 lines)
```

For detailed architecture documentation, see [ARCHITECTURE.md](docs/ARCHITECTURE.md).

### Testing

**Rust Tests (218 passing, 7 ignored):**
```bash
# Run all Rust tests
cargo test

# Run with output
cargo test -- --nocapture

# Run specific test
cargo test test_conflict_detection

# Run linter
cargo clippy

# Format code
cargo fmt
```

**Shell Script Tests (4 scripts):**
```bash
# Test file watcher functionality
./test-file-watcher.sh

# Test version synchronisation
./test-sync-version.sh

# Test release automation
./test-tag-release.sh

# Test escape key behaviour
./scripts/test-escape-key.sh
```

### Version Management

**Fully automated release process** - one command does everything:

```bash
# Create a new release (updates all files, commits, and tags)
./scripts/tag-release.sh 1.1.0

# Then push to GitHub
git push origin main && git push origin v1.1.0
```

**What happens automatically:**
1. ✅ Updates `Cargo.toml` version (single source of truth)
2. ✅ Syncs version to all documentation files:
   - README.md (version badge)
   - SECURITY.md
   - docs/ARCHITECTURE.md
   - docs/DESIGN_DECISIONS.md
3. ✅ Updates `Cargo.lock` via `cargo check`
4. ✅ Commits all changes with proper message
5. ✅ Creates git tag `vX.Y.Z`
6. ⚠️  Reminds you to push to GitHub (manual step)

**Manual version sync** (if needed):
```bash
./scripts/sync-version.sh  # Reads version from Cargo.toml and updates docs
   ```

**Test Coverage**:
- ✅ Core: 51 tests (parser, conflict detection, validation, types, Lua config, sandbox)
- ✅ Danger Detection: 28 tests (patterns, entropy, integration)
- ✅ Config Management: 50 tests (atomic writes, backups, transactions, validator)
- ✅ UI Components: 32 tests (controller, undo/redo, backup dialog, layout)
- ✅ IPC: 12 tests (1 ignored, it needs a running Hyprland)
- ✅ Hostile Lua: 10 integration tests (`tests/hostile_lua.rs`)
- ✅ Doc tests: 36 (6 more are marked `ignore`)

### Code Quality Standards

- **100% Safe Rust**: No `unsafe` blocks, enforced by `unsafe_code = "forbid"`
- **No Panicking Shortcuts**: `unwrap`, `expect` and `panic!` are denied by clippy in production code; `clippy.toml` allows them in tests
- **Clippy Clean**: Zero warnings with these lints applied through `[lints] workspace = true`
- **British English**: Consistent spelling in code, comments, and documentation
- **Comprehensive Documentation**: All public APIs documented with examples

---

## Technical Highlights

> **For potential employers and code reviewers**

### Design Patterns Demonstrated

1. **[MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) Architecture**: Clean separation of concerns (Model, View, Controller)
2. **[Builder Pattern](https://en.wikipedia.org/wiki/Builder_pattern)**: GTK4 widget construction with fluent API
3. **[Command Pattern](https://en.wikipedia.org/wiki/Command_pattern)**: Undo/redo system (Ctrl+Z / Ctrl+Shift+Z, 20-level snapshot history)
4. **[Transaction Pattern](https://en.wikipedia.org/wiki/Database_transaction)**: [ACID](https://en.wikipedia.org/wiki/ACID) properties for config file operations
5. **[Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern)**: GTK signal handlers for reactive UI updates

### Performance Optimisations

- **[O(1)](https://en.wikipedia.org/wiki/Big_O_notation#Orders_of_common_functions) Conflict Detection**: HashMap-based instead of [O(n²)](https://en.wikipedia.org/wiki/Big_O_notation#Orders_of_common_functions) nested loops
- **[Lazy Evaluation](https://en.wikipedia.org/wiki/Lazy_evaluation)**: Conflict detection only when keybindings change
- **Efficient Parsing**: Nom combinators with [zero-copy](https://en.wikipedia.org/wiki/Zero-copy) string slicing
- **Normalised Keys**: Pre-normalised KeyCombo for consistent hashing

### Security Considerations

- **Defence in Depth**: Three independent validation layers
- **Whitelist Validation**: Deny by default, allow explicitly
- **Entropy Detection**: [Shannon entropy](https://en.wikipedia.org/wiki/Entropy_(information_theory)) catches encoded payloads (innovation)
- **Atomic Operations**: Config never corrupted, even on power loss
- **Memory Safety**: Rust's [ownership system](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) prevents entire classes of vulnerabilities

### Modern Rust Practices

- **Error Handling**: `Result<T, E>` with [`thiserror`](https://docs.rs/thiserror/) for custom errors
- **[Interior Mutability](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)**: [`Rc<RefCell<T>>`](https://doc.rust-lang.org/std/cell/struct.RefCell.html) for shared state in GTK callbacks
- **Lifetime Annotations**: `'a` lifetimes prevent [dangling references](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#dangling-references)
- **Trait Derivation**: `#[derive(Debug, Clone, PartialEq, Eq, Hash)]`
- **Module Organisation**: Clear separation by domain (config, core, ui)

---

## Roadmap

### Current Status: v1.3.0 Released ✅

All planned features are implemented and production-ready. The project has completed:

**Core Features:**
- ✅ **Full CRUD Operations**: Create, read, update, delete keybindings
- ✅ **Real-Time Conflict Detection**: O(1) HashMap-based detection
- ✅ **Defence-in-Depth Security**: Injection prevention, danger detection, config validation, and optional Bubblewrap sandboxing
- ✅ **Undo/Redo**: Full snapshot-based history with Ctrl+Z / Ctrl+Shift+Z (20-level depth)
- ✅ **Automatic Backups**: Timestamped backups with atomic writes
- ✅ **Export/Import**: Replace and Merge modes for sharing configs
- ✅ **Conflict Resolution UI**: Visual conflict resolution dialog
- ✅ **Live Hyprland IPC**: Automated `hyprctl reload` integration
- ✅ **Live File Monitoring**: Automatic UI refresh on external config changes
- ✅ **Search Persistence**: Filters maintained across all operations
- ✅ **Escape Key Support**: All dialogs closable with Escape
- ✅ **Keycombo Assistance**: Inline availability feedback with suggested free alternatives while editing
- ✅ **Bubblewrap Sandbox Toggle**: Optional sandboxing for `exec` bindings with no network access
- ✅ **Config Permission Warnings**: Detects world-readable, world-writable, and wrong-owner config files
- ✅ **ARM64 Builds**: GitHub Actions produces both x86_64 and aarch64 binaries

**Unreleased (since v1.3.1):**
- ✅ **Complete bind syntax**: every flag combination, `bindd` descriptions, submaps, `source =` files
- ✅ **In-place config writes**: only changed lines are touched, variables and comments survive
- ✅ **Edit dialog**: key recording, searchable dispatcher list, description and submap fields
- ✅ **Feedback**: status banner, highlighted conflict rows, list footer, error dialogs for apply and import
- ✅ **CLI**: `list --json`
- ✅ **Lua configs**: read through a sandboxed Lua, single-line binds rewritten in place, code-generated binds changed through appended overrides

**Quality Assurance (Phases 7.1-10.0):**
- ✅ **Phase 7.1**: Code comments audit (100% documentation coverage)
- ✅ **Phase 7.2**: Documentation files audit (98 issues fixed, 100% accurate)
- ✅ **Phase 7.3**: Project organisation cleanup (100% clean structure)
- ✅ **Phase 7.4**: Test coverage audit (all scripts inventoried)
- ✅ **Phase 7.5**: Modular test creation (shell test scripts, 100% pass rate)
- ✅ **Phase 8.0**: UX enhancements (search persistence + Escape key support)
- ✅ **Phase 9.0**: Documentation polish & release preparation (v1.2.0 published)
- ✅ **Phase 10.0**: Post-release UX refinements (keycombo assistance + layout polish)

### Future Enhancements (Post v1.3.0)

Potential features being considered for future releases:

- **Multi-Monitor Awareness**: Per-monitor keybinding support
- **Plugin Architecture**: Custom validators and extensions
- **Accessibility Review**: WCAG 2.1 AA evaluation and improved screen-reader labelling
- Community feedback and suggestions are welcomed!

---

## Project Policies

### API Stability & Versioning

**Semantic Versioning**: This project follows [Semantic Versioning 2.0.0](https://semver.org/):
- **MAJOR** (v2.0.0): Breaking changes to config file format or public APIs
- **MINOR** (v1.1.0): New features, backward-compatible changes
- **PATCH** (v1.0.1): Bug fixes, no new features

**Current Status (v1.3.0)**:
- Config file format is **stable** - no breaking changes planned for v1.x
- Public Rust APIs (for library use) are **unstable** - may change before v2.0.0
- CLI interface is **stable** - commands and options will remain backward-compatible

**Deprecation Policy**:
- Deprecated features will be supported for at least one MINOR version
- Warnings will be shown in CLI output before removal
- **Migration Guides**: Detailed upgrade guides are provided in release notes and `CHANGELOG.md`

### Accessibility

**Current Features**:
- **Keyboard Navigation**: Full application control via Tab, Arrow keys, Enter, and Escape (closes all dialogs)
- **GTK Accessibility**: Inherits GTK4's built-in accessibility support (screen readers, high contrast)
- **Clear Visual Feedback**: Conflict warnings, validation errors with colour coding

**Future Plans**:
- WCAG 2.1 Level AA compliance evaluation
- Keyboard shortcut customisation
- Improved screen reader support with ARIA-like labeling

### Internationalisation (i18n)

**Current Status**: English only

**Future Plans** (Post v1.3.0):
- **Planned**: Support for multiple languages using Rust `fluent` or `gettext` crates
- **UI Strings**: All user-facing text will be extracted to translation files
- **Priority Languages**: Based on community demand (likely German, French, Spanish first)

**Contributions Welcome**: If you're interested in helping with translations, please open an issue or pull request to discuss implementation approach.

---

## Documentation

This project maintains comprehensive technical documentation for developers, contributors, and security researchers.

### Core Documentation

| Document                                            | Description                                                  | Audience                |
|-----------------------------------------------------|--------------------------------------------------------------|-------------------------|
| **[README.md](README.md)**                          | Project overview, installation, usage, and quick start       | Users & Contributors    |
| **[ARCHITECTURE.md](docs/ARCHITECTURE.md)**         | System design, component interaction, data flow diagrams     | Developers              |
| **[DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md)** | Rationale for major architectural choices and trade-offs     | Developers & Architects |
| **[SECURITY.md](SECURITY.md)**                      | Security architecture, threat model, vulnerability reporting | Security Researchers    |
| **[CONTRIBUTING.md](CONTRIBUTING.md)**              | How to report bugs, request features, and give feedback      | Contributors            |

### Deep Dives

| Document | Description |
|----------|-------------|
| **[ENTROPY_DETECTION.md](docs/ENTROPY_DETECTION.md)** | Shannon entropy theory, implementation, empirical validation |

**ENTROPY_DETECTION.md** provides a comprehensive technical analysis of using Shannon entropy for detecting obfuscated malicious commands (base64/hex encoding). It covers:
- Shannon entropy fundamentals and mathematical foundation
- Implementation decisions (threshold selection, detection order)
- Theory vs. practice gap (why empirical validation matters)
- Comprehensive empirical validation (218 passing tests, 7 ignored)
- Future research directions

This document demonstrates rigorous engineering methodology: theory-guided, empirically-validated security design.

### Quick Navigation

- **Want to understand the system?** → [ARCHITECTURE.md](docs/ARCHITECTURE.md)
- **Want to know why decisions were made?** → [DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md)
- **Want to report a security issue?** → [SECURITY.md](SECURITY.md)
- **Want to contribute or give feedback?** → [CONTRIBUTING.md](CONTRIBUTING.md)
- **Curious about entropy detection?** → [ENTROPY_DETECTION.md](docs/ENTROPY_DETECTION.md)

---

## Contributing

**Contributions are welcome!** This project is open to community contributions. We welcome:

- **Code Contributions**: Bug fixes, new features, performance improvements
- **Bug Reports**: Please open an issue with reproduction steps
- **Feature Requests**: Describe your use case and desired behaviour
- **Documentation**: Improvements to guides, examples, and clarity
- **Security Reports**: See [SECURITY.md](SECURITY.md) for responsible disclosure

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on how to contribute, including code quality standards, testing requirements, and the pull request process.

---

## License

This project is licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for full details.

---

## Acknowledgements

This project stands on the shoulders of giants. Special thanks to:

### Core Technologies
- **[Hyprland](https://hypr.land/)**: Vaxry and contributors for the outstanding dynamic tiling Wayland compositor
- **[GTK Project](https://www.gtk.org/)**: GNOME Foundation for the powerful and accessible GUI toolkit
- **[Rust Language](https://www.rust-lang.org/)**: The Rust Foundation and community for memory-safe systems programming
- **[Cargo](https://doc.rust-lang.org/cargo/)**: The Rust package manager that makes dependency management effortless

### Key Libraries
- **[Nom](https://github.com/rust-bakery/nom)**: Geal (Geoffroy Couprie) for the elegant parser combinator library
- **[gtk4-rs](https://gtk-rs.org/)**: The GTK Rust bindings team for comprehensive Rust GTK4 bindings (gtk4, glib, gio, gdk)
- **[mlua](https://github.com/mlua-rs/mlua)**: Embedded Lua for reading `hyprland.lua` configs
- **[Clap](https://github.com/clap-rs/clap)**: For the ergonomic command-line argument parsing
- **[Serde](https://serde.rs/)**: For the powerful serialization framework
- **[jiff](https://github.com/BurntSushi/jiff)**: Andrew Gallant for date and time handling (backup timestamps in local time)
- **[Regex](https://github.com/rust-lang/regex)**: For pattern matching in security validation
- **[thiserror](https://github.com/dtolnay/thiserror)**: David Tolnay for elegant error handling
- **[anyhow](https://github.com/dtolnay/anyhow)**: David Tolnay for flexible error handling
- **[notify](https://github.com/notify-rs/notify)**: For cross-platform filesystem event monitoring
- **[atomic-write-file](https://github.com/google/atomic-write-file)**: Google for safe atomic file operations

### Documentation & Standards
- **[OWASP](https://owasp.org/)**: For security testing methodology and best practices
- **[MITRE ATT&CK](https://attack.mitre.org/)**: For threat intelligence framework
- **[Shannon (1948)](https://en.wikipedia.org/wiki/Claude_Shannon)**: Claude Shannon for information theory foundations
- **[GNOME HIG](https://developer.gnome.org/hig/)**: For human interface design guidelines

### Community & Ecosystem
- **Rust Community**: For exceptional tooling, documentation, and support
- **Arch Linux Community**: For comprehensive packaging and documentation
- **Wayland Developers**: For the modern display server protocol
- **Open Source Contributors**: Everyone who maintains the libraries this project depends on

---

## Contact

**Developer**: Eric Jingryd
**Email**: tidynest@proton.me
**System**: Arch Linux (TidyNest)

---

## Project Stats

### Codebase
- **Primary Language**: Rust 1.83+
- **Total Project Files**: 64 Rust files + 6 Markdown files + 7 shell scripts + 4 config files + 13 screenshots
- **Total Lines of Code**: 17,071 lines across entire project
  - Rust source code: 11,249 lines (64 .rs files: 49 production + 15 test modules)
  - Documentation: 4,388 lines (6 .md files: README, CONTRIBUTING, SECURITY, ARCHITECTURE, DESIGN_DECISIONS, ENTROPY_DETECTION)
  - Shell scripts: 1,243 lines (7 .sh files: 4 test scripts + 2 automation scripts + 1 utility script)
  - Configuration: 191 lines (.toml, .css, .conf files)
  - Screenshots: 13 images (~700 KB total, organized by workflow: interface, search, CRUD operations, conflicts with button close-up, backups, import/export)
- **Production Code**: 8,175 lines (Rust code excluding tests)
- **Test Code**: 3,074 lines (27% of Rust code, 15 test modules)
- **Documentation Coverage**: 100% of public APIs with examples

### Quality Metrics
- **Test Coverage**:
  - Rust tests: 218 passing (182 unit + 36 doc tests)
    - 7 ignored (1 needs a running Hyprland, 6 are doc examples)
    - 0 failures
  - Shell script tests: 26 passing (3 test scripts covering automation, file monitoring, and Escape key verification)
    - 100% pass rate
    - 0 failures
- **Security**: 3-layer validation system (injection prevention, danger detection, entropy analysis)
- **Performance**: O(1) conflict detection, <5μs for 500 bindings
- **Dependencies**: 29 direct dependencies, all security-audited
- **Build Time**: ~8-9 seconds (clean release build on modern hardware)

### Architecture
- **Design Pattern**: Model-View-Controller (MVC)
- **Modules**: 5 main modules (config, core, ui, ipc, bin)
- **Components**: 7 reusable UI widgets
- **Atomic Operations**: All file writes use atomic rename strategy
- **Live Monitoring**: inotify-based file watching with zero CPU overhead when idle

---

**Made with 🦀 Rust and GTK4**

*Professional-grade configuration management for Hyprland users*
