# Lecture 30 — Compressing & Archiving

## ⭐ One Line Summary
**Compressing** = reduce file size | **Archiving** = bundle files/dirs into one file | Usually done together.

---

## 📌 Compression Tools Comparison

| Tool | Extension | Speed | Compression Ratio |
|---|---|---|---|
| `gzip` | `.gz` | ⚡ Fastest | Medium |
| `bzip2` | `.bz2` | 🐢 Slower | Better than gzip |
| `xz` | `.xz` | 🐢🐢 Slowest | Best (smallest size) |

---

## 🗜️ Compressing a Single File

```bash
# Compress (original file gets deleted automatically)
gzip file1          # → file1.gz
bzip2 file1         # → file1.bz2
xz file1            # → file1.xz

# Decompress
gzip -d file1.gz    # or: gunzip file1.gz
bzip2 -d file1.bz2  # or: bunzip2 file1.bz2
xz -d file1.xz      # or: unxz file1.xz
```

> ⚠️ After compression, the **original file is deleted** — only the compressed version remains.

---

## 📦 Archiving with `tar`

### Why Archive?
Compression tools work on **single files only**.
If you have a directory → archive it first → then compress.

```
dir/
 ├── file1
 ├── subdir/
 │    └── file2
 └── file3
      ↓  tar
  archive.tar   ← one file, ready to compress
```

### Core `tar` Options

| Option | Meaning |
|---|---|
| `-c` | **C**reate a new archive |
| `-x` | e**X**tract from archive |
| `-t` | lis**T** archive contents |
| `-f` | **F**ile name (always required) |
| `-v` | **V**erbose — show what's happening |

### Create & Extract Archive (no compression)
```bash
# Create
sudo tar -cf etc-backup.tar /etc
#           ↑               ↑
#        archive name     source dir

# List contents
tar -tf etc-backup.tar

# Extract
tar -xf etc-backup.tar
```

> **Note:** Archive size ≈ original size (e.g. 27M) — no compression yet.

---

## 🔥 Compress + Archive Together

### Using gzip (`-z`)
```bash
# Create
sudo tar -czf etc-2.tar.gz /etc

# Extract
tar -xzf etc-2.tar.gz
```

### Using bzip2 (`-j`)
```bash
# Create
sudo tar -cjf etc-4.tar.bz2 /etc

# Extract
tar -xjf etc-4.tar.bz2
```

### Using xz (`-J` capital J)
```bash
# Create
sudo tar -cJf etc-5.tar.xz /etc

# Extract
tar -xJf etc-5.tar.xz
```

---

## 📊 Real Results (from practice)

| File | Size | Tool |
|---|---|---|
| `etc-backup.tar` | 27M | No compression |
| `etc-2.tar.gz` | 5.5M | gzip |
| `etc-4.tar.bz2` | 4.5M | bzip2 |
| `etc-5.tar.xz` | 3.4M | xz |

---

## ⏱️ Measure Compression Time

```bash
time gzip file      # fast
time xz file        # much slower but smaller
```

---

## 🎯 When to Use What?

| Situation | Use |
|---|---|
| Daily backups, logs | `gzip` — fast enough |
| Balance size & speed | `bzip2` |
| Distributing software, uploading | `xz` — smallest size |

---

## ⚠️ Common Mistake
```
-z = gzip
-j = bzip2
-J = xz   ← capital J (easy to mix up!)
```

---

## 🔑 Quick Reference

```bash
# Archive only
tar -cf  archive.tar  /dir    # create
tar -tf  archive.tar          # list
tar -xf  archive.tar          # extract

# Archive + Compress
tar -czf archive.tar.gz  /dir   # gzip
tar -cjf archive.tar.bz2 /dir   # bzip2
tar -cJf archive.tar.xz  /dir   # xz

# Extract compressed
tar -xzf archive.tar.gz
tar -xjf archive.tar.bz2
tar -xJf archive.tar.xz
```

---

## 💡 My Notes
- Archiving alone doesn't save space — always combine with compression
- `sudo` needed when archiving system dirs like `/etc`
- The `-f` option must always point to the archive filename
- `tar` preserves metadata (permissions, ownership, timestamps)
- When extracting without `sudo`, permissions from original archive may not restore correctly
