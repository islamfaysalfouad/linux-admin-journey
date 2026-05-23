# Lecture 02 — Linux Distributions, Download Debian & Rocky

## 📌 Key Concepts

### What is a Distribution?
A Linux distribution = **Linux Kernel + GNU tools + Package Manager + Apps**

Every distro ships with:
- `text` → default apps (pre-installed)
- `company` → who maintains it
- Their own packaging format and update cycle

### Why So Many Distros?
- GPL license = anyone can take the code and build on it
- Different goals: enterprise, desktop, minimal, security, etc.

---

## 📦 Distribution Families Summary

### Debian Family
```
Debian (the base)
  └── Ubuntu (most popular desktop)
        └── Linux Mint (beginner friendly)
```
- Package format: `.deb`
- Package manager: `apt` / `dpkg`

### Red Hat Family
```
Red Hat Enterprise Linux (RHEL) — paid, enterprise
  ├── Fedora — free, cutting edge, upstream for RHEL
  ├── CentOS Stream — upstream testing for RHEL
  └── Rocky Linux / AlmaLinux — free RHEL clones
```
- Package format: `.rpm`
- Package manager: `dnf` / `yum` / `rpm`

---

## 🔑 Key Difference: Debian vs Red Hat

| | Debian/Ubuntu | Red Hat/Rocky |
|---|---|---|
| Package | `.deb` | `.rpm` |
| Manager | `apt` | `dnf` |
| Use case | Personal, cloud | Enterprise, corporate |
| Cert | — | RHCSA / RHCE |

---

## 💡 My Notes
- We use **Rocky Linux** (Red Hat family) + **Debian** in this course
- Rocky = best for RHCSA prep
- Debian = great for understanding the other major family
- Always download from official sites: rockylinux.org / debian.org
