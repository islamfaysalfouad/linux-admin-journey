# Lecture 30 — Compressing & Archiving

## ⭐ الفكرة في جملة واحدة
Compressing = بتصغر حجم الـ file | Archiving = بتجمع files/dirs في file واحد — وغالباً بتعملهم مع بعض.

---

## 📌 Compression Tools

### المقارنة بين الـ 3 tools

| Tool | Extension | Speed | Compression |
|---|---|---|---|
| `gzip` | `.gz` | ⚡ أسرع | متوسطة |
| `bzip2` | `.bz2` | 🐢 أبطأ | أحسن من gzip |
| `xz` | `.xz` | 🐢🐢 أبطأ | الأقوى |

> **ملاحظتك الذكية ✅:** gzip أسرع بس bzip2 بتضغط أكتر، وxz الأكتر تضغيطاً بس بتاخد وقت أطول.

### Compress a single file
```bash
gzip file1        # → file1.gz     (الأصل اتحذف)
bzip2 file1       # → file1.bz2
xz file1          # → file1.xz
```

### Decompress
```bash
gzip -d file1.gz      # أو: gunzip file1.gz
bzip2 -d file1.bz2    # أو: bunzip2 file1.bz2
xz -d file1.xz        # أو: unxz file1.xz
```

### ⚠️ مهم
- بعد الـ compress الـ original file بيتحذف تلقائياً
- الـ extension بيعرفك الـ file محضوط بإيه
- نفس الـ commands للـ decompress بس `-d`

---

## 📦 Archiving with `tar`

### ليه Archiving؟
- الـ compression بتشتغل على file واحدة بس
- لو عندك directory → لازم تعمل archive الأول عشان تجمعه في file واحدة
- بعدين تعمل compress عليه

```
dir/
 ├── file
 ├── dir2/
 │    └── file
 └── file
        ↓ tar
  archive.tar   ← file واحدة تقدر تضغطها
```

### tar Options الأساسية

| Option | معناه |
|---|---|
| `-c` | create — اعمل archive جديد |
| `-x` | extract — فك الـ archive |
| `-t` | list — اعرض محتوى الـ archive |
| `-f` | file — اسم الـ archive (لازم دايماً) |
| `-v` | verbose — وريني اللي بيحصل |

### عمل Archive (بدون compression)
```bash
tar -cf etc-backup.tar /etc
#       ↑              ↑
#    اسم الـ archive   الـ dir اللي هتعمله archive
```
> **ملاحظة:** الـ size هيبقى تقريباً نفس الـ original (27M مثلاً) — لأن مفيش compression لسه.

### فك Archive
```bash
tar -xf etc-backup.tar
```
> بيرجع الـ `/etc` في نفس المكان الأصلي تلقائياً.

---

## 🔥 Compress + Archive معاً (الأقوى)

### باستخدام gzip
```bash
sudo tar -czf etc-2.tar.gz /etc
#           ↑
#        z = gzip
```
```bash
# النتيجة: etc-2.tar → 25M | etc-2.tar.gz → 5.5M
```

### باستخدام bzip2
```bash
sudo tar -cjf etc-4.tar.bz2 /etc
#           ↑
#        j = bzip2
# النتيجة: 4.5M (أحسن من gzip)
```

### باستخدام xz
```bash
sudo tar -cJf etc-5.tar.xz /etc
#           ↑
#        J = xz (capital J)
# النتيجة: 3.4M (الأقوى)
```

### فك Compressed Archive
```bash
tar -xzf etc-2.tar.gz    # فك gzip archive
tar -xjf etc-4.tar.bz2   # فك bzip2 archive
tar -xJf etc-5.tar.xz    # فك xz archive
```

---

## ⏱️ قياس الوقت مع `time`
```bash
time gzip file      # بيوريك كام وقت أخدت العملية
time xz file        # xz أبطأ بكتير من gzip
```
> استخدمه عشان تشوف الفرق الحقيقي بين الـ tools.

---

## 📊 مقارنة النتائج العملية (من تجربتك)

| Archive | Size | Notes |
|---|---|---|
| `etc-backup.tar` | 27M | archive بس، مفيش compression |
| `etc-2.tar.gz` | 5.5M | gzip compression |
| `etc-4.tar.bz2` | 4.5M | bzip2 — أحسن من gzip |
| `etc-5.tar.xz` | 3.4M | xz — الأقوى |

---

## ⚠️ تصحيح مهم
كتبت في ملاحظاتك إن `tar -xzf` بيستخدم `gzip` لما بيعمل extract من `.tar.gz` ✅ صح.
بس لاحظ:
- `-z` = gzip
- `-j` = bzip2  
- `-J` = xz (capital J مش صغير)

ده اللي ممكن يتلخبط — الـ `J` الكبيرة هي xz.

---

## 💡 ملاحظاتك الكويسة ✅
- فاهم إن الـ archiving مش بيمسح الـ dir الأصلي — بيعمل copy
- لاحظت إن الـ size بيفرق بين الـ 3 tools فعلاً وجربت بنفسك
- فهمت إن الـ compression بتشتغل على الـ algorithm المختلف = نتيجة مختلفة

---

## 💡 My Notes
- `tar -cf` = create | `tar -xf` = extract | `tar -tf` = list
- `-z` gzip | `-j` bzip2 | `-J` xz
- Archive أول → compress تاني = أحسن نتيجة
- `sudo` لازم لما بتعمل archive لـ `/etc` عشان في files محتاجة permissions
