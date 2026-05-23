# Lecture 01 — Intro & Linux History

## 📌 Key Concepts

### The Origin Story
- **1964** — Bell Labs, General Electric, and MIT started project **Multics**
- The 3 companies wanted to build an OS for mainframes
- Bell Labs left the project → started their own called **Unics**
- **1970** — Unics rewritten in **B Lang** → became the first real OS
- **1973** — Rewritten again in **C Lang** → became **Unix**

### BSD (Berkeley Software Distribution)
- **1976** — Berkeley University students used Unix and built on top of it
- They added features and new versions → called it **BSD**
- Bell Labs sent **NDA** (Non-Distribution Agreement) → sued universities
- Result: Unix became closed source, companies had to buy a license

### Unix Distributions by Company
| Company | Their Unix Version |
|---|---|
| IBM | AIX |
| HP | HP-UX |
| Apple | macOS X |
| Sun | Sun Solaris |

### GNU & Richard Stallman 🦬
- Researchers couldn't work freely because of Bell Labs monopoly
- **Richard Stallman** → spiritual father of Linux
- Started **GNU (GNU's Not Unix)** → open source alternative
- License: **GPL (General Public License)**
  - Code is open, anyone can see and modify it
  - But if you modify it, you MUST share your changes

### Linus Torvalds 🐧
- GNU had everything EXCEPT a kernel
- **Linus Torvalds** built a new kernel from scratch
- Posted online, asked for feedback and volunteers to test
- People contributed → combined GNU + Linux Kernel = **GNU/Linux**

---

## 🏗️ Linux Architecture (Layers)

```
┌─────────────────────────────┐
│          Apps / GUI         │  ← User interacts here
├─────────────────────────────┤
│           Shell             │  ← Interprets commands (CLI)
├─────────────────────────────┤
│           Kernel            │  ← Heart of the OS
├─────────────────────────────┤
│          Hardware           │  ← CPU, RAM, Disk
└─────────────────────────────┘
```

- **Libraries** → reusable code Apps use
- **Shell** → takes your command and talks to Kernel
- **Kernel** → talks directly to Hardware
- **CLI** → terminal lives here | **GUI** → desktop lives here

### Software Types
- **Compiler** → converts code to executable (.exe) once
- **Interpreter** → runs code line by line every time

---

## 📦 Linux Distributions

### Debian Family 🔵
```
Debian
  └── Ubuntu
        └── Linux Mint
```

### Red Hat Family 🔴
```
Red Hat
  ├── Fedora (developers + new features testing)
  │     └── RHEL (Red Hat Enterprise Linux)
  │           └── CentOS → Rocky Linux (after CentOS changed)
  │                 └── AlmaLinux
  └── Updates every 6 months (stable) / 3 months (Fedora)
```

> **Note:** Rocky Linux = the new CentOS after Red Hat changed it. Rocky version 8 is the closest to the original.

### Rocky Install Types
- **Minimal** — no GUI, just CLI
- **DVD** — full install with GUI
- **Boot** — smallest, downloads rest from internet

### Open Source ≠ Always Free
- Red Hat is open source ✅ but NOT free 💰
- You pay for: patches, updates, support
- Community versions (Fedora, Rocky) = free

---

## 💡 My Notes
- Richard Stallman = open source philosophy
- Linus Torvalds = the actual kernel
- GNU/Linux = both together = what we call "Linux"
- Red Hat family = enterprise world (RHCSA exam is based on it)
- Debian family = more common for personal servers and cloud
