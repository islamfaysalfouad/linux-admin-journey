# Lecture 05 — Accessing Shell, Terminal & Switch TTY

## 📌 Key Concepts

### The Stack: How You Talk to Linux
```
You
 ↓
Terminal (Shell Emulator)    ← the window/app you open
 ↓
Shell (e.g. Bash)            ← interprets your commands
 ↓
Kernel                       ← executes them
 ↓
Hardware
```

---

## 🖥️ Shell Prompt Explained

### Rocky Linux prompt:
```
faysal @ localhost : ~ $
  ↑         ↑       ↑  ↑
user     hostname  cwd  shell prompt
                    |
                  ~ = home directory (shortcut for /home/username)
```

### Debian prompt:
```
islam @ debian : ~/dir $
```

- `$` → regular user
- `#` → root user (superuser)
- `~` → means you're in your home directory (`/home/username`)

---

## 📟 TTY (TeleType Terminal)

### What is TTY?
- Old concept from physical terminals connected to mainframes
- Linux kept the name — now it's virtual terminals
- Linux gives you **6 TTY sessions** by default (tty1 → tty6)

### How to Switch TTY
```bash
Ctrl + Alt + F3    # switch to tty3 (example)
Ctrl + Alt + F1    # usually = GUI (desktop)
Ctrl + Alt + F2    # first text terminal
```

- **tty2** → usually where GUI lives (if installed)
- **tty3 → tty6** → pure CLI terminals

### Check Your Current TTY
```bash
tty
```
Output example:
```
/dev/pts/0    ← if you're in a terminal emulator inside GUI
/dev/tty3     ← if you're in a real TTY
```

### Pseudo Terminals (pts)
- When you open a terminal app inside GUI → it creates a **pseudo screen**
- Linux tracks it as `/dev/pts/0`, `/dev/pts/1`, etc.
- Open 3 terminals → you get pts/0, pts/1, pts/2
- `tty` command shows which one you're on

---

## 🐚 Shell Types

### Bash (Bourne-Again Shell)
- Default shell on almost every Linux distro
- Evolution: `sh` (Bourne Shell, old Unix) → `bash` (the modern version)
- You can change your shell if you want (`zsh`, `fish`, etc.)

---

## 🔑 Key Commands

| Command | What it does |
|---|---|
| `tty` | Shows your current terminal device |
| `echo $SHELL` | Shows your current shell |
| `Ctrl+Alt+F1-F6` | Switch between TTY sessions |

---

## 💡 My Notes
- TTY = virtual terminal, Linux has 6 by default
- Terminal app inside GUI = pseudo terminal (pts)
- `$` = regular user, `#` = root — never forget this
- Bash is the shell, terminal is just the window around it
- `~` always means your home folder `/home/yourname`
