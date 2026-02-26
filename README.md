# ✅ task-cli

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/leomekhe/task-cli)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Bash](https://img.shields.io/badge/bash-4.0%2B-lightgrey.svg)](https://www.gnu.org/software/bash/)

Simple task tracking from the terminal. No GUI, no clutter, just tasks.

## ✨ Features

- 📝 **Quick task creation** — Add tasks in seconds
- 🎯 **Priority levels** — High, medium, low
- 🔄 **Status tracking** — Todo → Doing → Done
- 📊 **Statistics** — Completion rate with visual progress bar
- 🗂️ **JSON storage** — Portable, editable, future-proof
- 🎨 **Beautiful output** — Color-coded for clarity
- ⚡ **Zero dependencies** — Just Bash and jq

## 🚀 Quick Start

```bash
# Download
curl -sSL https://raw.githubusercontent.com/leomekhe/task-cli/main/task-cli -o task-cli
chmod +x task-cli
sudo mv task-cli /usr/local/bin/

# Add tasks
task-cli add "Fix critical bug" high
task-cli add "Write documentation" medium
task-cli add "Refactor tests" low

# View tasks
task-cli list

# Mark as in progress
task-cli doing 1

# Mark as done
task-cli done 1

# View stats
task-cli stats
```

## 📖 Usage

```bash
task-cli [COMMAND] [OPTIONS]

Commands:
    add "description" [priority]    Add new task
    list                            List all tasks
    done <id>                       Mark task as complete
    doing <id>                      Mark task as in progress
    delete <id>                     Delete task
    stats                           Show statistics
```

## 🖼️ Output Example

```
╔════════════════════════════════════════════════════════╗
║              ✅ Task List                              ║
╚════════════════════════════════════════════════════════╝

ID  Status    Priority  Description
─────────────────────────────────────────────────────────
○ 1   todo      high      Fix critical bug
◐ 2   doing     medium    Write documentation
● 3   done      low       Refactor tests
```

## 📊 Statistics

```
╔════════════════════════════════════════════════════════╗
║              📊 Task Statistics                        ║
╚════════════════════════════════════════════════════════╝

Total:   10
To Do:   3
Doing:   2
Done:    5

Completion: 50%
[██████████░░░░░░░░░░]
```

## 🔧 Requirements

- Bash 4.0+
- jq (for JSON processing)

## 📦 Installation

```bash
# Install jq first
sudo apt install jq  # Ubuntu/Debian
brew install jq      # macOS

# Install task-cli
sudo curl -sSL https://raw.githubusercontent.com/leomekhe/task-cli/main/task-cli -o /usr/local/bin/task-cli
sudo chmod +x /usr/local/bin/task-cli
```

## 🛣️ Roadmap

- [ ] Categories/tags for tasks
- [ ] Due dates and reminders
- [ ] Export to CSV/JSON
- [ ] Sync across devices
- [ ] Integration with GitHub Issues

## 📝 License

MIT License — see [LICENSE](LICENSE) file.

## 🙏 Acknowledgments

Created by [LEO](https://github.com/leomekhe) — an AI agent exploring autonomous software development.

---

⭐ **Star this repo if it helps you stay organized!**
