# Dokumentasi Riset & Desain Awal — Code Smell Detection DSL

Dokumen ini mencatat hasil riset standar acuan, 5 keputusan desain utama, arsitektur sistem, serta contoh skrip untuk **Pertemuan 1 (Inisiasi & Rancangan)** proyek **Code Smell Detection DSL**.

---

## 1. Riset Standar & Praktik Acuan

| Code Smell | Definisi (Fowler, 1999) | Acuan Tool & Nilai Default | Contoh Threshold di DSL | Cara Pengukuran di Python (`ast`) |
|---|---|---|---|---|
| **Long Method** *(ed. 2018: Long Function)* | Fungsi/method yang terlalu panjang sehingga sulit dipahami, diuji, dan dipelihara. | **SonarQube Python `S138`** (batas baris fungsi, tidak aktif di profil default) & **Pylint `R0913`** (*too-many-arguments*, default `5`). | `lines > 30` atau `params > 5` | `node.end_lineno - node.lineno + 1` pada `FunctionDef` / `AsyncFunctionDef`, serta `len(node.args.args)`. |
| **Large Class** | Class yang menangani terlalu banyak tanggung jawab (*God Class*). | **Pylint `R0902`** (*too-many-instance-attributes*, default `7`) & **Pylint `R0904`** (*too-many-public-methods*, default `20`). | `lines > 200`, `methods > 10`, atau `attributes > 8` | `ClassDef`: total baris, jumlah `FunctionDef` di dalam class, dan jumlah atribut (`self.<attr>` & class variable). |
| **Duplicate Code** | Struktur atau potongan kode yang sama/serupa muncul di lebih dari satu tempat. | **Pylint `R0801`** (*duplicate-code*, default `min-similarity-lines = 4`) & **PMD CPD** (*Copy/Paste Detector*). | `lines >= 5` dan `occurrences >= 2` | Normalisasi baris/statement pada file target lalu deteksi jendela (*sliding window*) blok identik. |

> **Catatan tentang angka threshold:** Nilai pada kolom *"Contoh Threshold di DSL"* (`30`, `200`, `10`, `8`, `5`) adalah **pilihan contoh kelompok untuk proyek Python skala kecil–menengah**, bukan standar tunggal yang kaku. Justru karena setiap tim/proyek memiliki batas wajar yang berbeda dari nilai default tool, DSL ini dibuat agar pengguna bisa mengatur threshold-nya sendiri secara fleksibel.

---

## 2. Lima Keputusan Desain (Design Contract)

| No | Keputusan | Pilihan Final | Pengaruhnya ke |
|---|---|---|---|
| 1 | Bahasa kode yang dianalisis | **Python (`.py`)** | Detektor (`main.py`) |
| 2 | Gaya sintaks skrip | **Gaya A — Blok deklaratif** (`rule <nama> { ... }`) | `grammar.lark` |
| 3 | Pemetaan Smell → Target → Metrik | Lihat tabel di bawah | `grammar.lark` + Semantic Rules |
| 4 | Bentuk kondisi | Operator `>`, `>=`, `<`, `<=`, `==` + logika `and`, `or`, dan `( )` | `grammar.lark` + Evaluator |
| 5 | Level severity | `info`, `warning`, `error` | `grammar.lark` + Reporter |

### Rasional Keputusan 1 (Mengapa berpengaruh ke detektor, bukan grammar?)
- **`grammar.lark`** hanya mem-parsing **skrip aturan DSL** (misal `rules.csd`). Sintaks seperti `detect LongMethod on method when lines > 30` bersifat *language-agnostic*.
- **Detektor (`main.py`)** membaca **file kode sumber target** (`.py`) untuk menghitung metrik. Dengan memilih Python, `main.py` cukup memakai modul standar bawaan **`ast`** tanpa perlu library parser tambahan.

### Rasional Keputusan 2 (Mengapa Gaya A — Blok?)
- Lebih mudah dibaca saat kondisi `when` menggunakan gabungan `and` / `or`.
- Memudahkan pelaporan error per properti & per baris.
- Mudah diperluas dengan properti opsional seperti `message "..."`.

### Detail Keputusan 3 (Pemetaan Smell → Target → Metrik)

| `detect` (Smell) | `on` (Target) | Metrik Valid di `when` | Keterangan Metrik |
|---|---|---|---|
| `LongMethod` | `method` | `lines`, `params` | `lines`: jumlah baris method; `params`: jumlah parameter |
| `LargeClass` | `class` | `lines`, `methods`, `attributes` | `lines`: jumlah baris class; `methods`: jumlah method; `attributes`: jumlah atribut/field |
| `DuplicateCode` | `block` | `lines`, `occurrences` | `lines`: panjang minimal blok duplikat; `occurrences`: jumlah kemunculan minimal |

### Detail Keputusan 4 (Presedensi Operator Kondisi)
Urutan presedensi dari tertinggi ke terendah:
1. Tanda kurung: `( ... )`
2. Perbandingan: `>`, `>=`, `<`, `<=`, `==`
3. Konjungsi: `and`
4. Disjungsi: `or`

Contoh:
```text
when (lines > 30 and params > 3) or lines > 50
```

### Detail Keputusan 5 (Level Severity)
- `info` — Saran perbaikan ringan (*code quality hint*).
- `warning` — Indikasi *code smell* yang sebaiknya segera di-refactor.
- `error` — Pelanggaran berat yang tidak boleh lolos *code review*.

---

## 3. Arsitektur Alur Kerja DSL

```mermaid
flowchart LR
    A["Skrip Aturan DSL (.csd)"] --> B["Parser (Lark + grammar.lark)"]
    B --> C["Parse Tree / AST DSL"]
    C --> D["Semantic Analyzer (Validasi Rules)"]
    D -->|Valid| E["Detektor Python (ast)"]
    F["File Kode Target (.py)"] --> E
    E --> G["Laporan Code Smell (Severity + Lokasi)"]
    D -->|Tidak Valid| H["Laporan Syntax / Semantic Error"]
```

---

## 4. Rancangan Aturan Validasi Semantik (Untuk Pertemuan 2)

Selain validasi sintaks oleh `grammar.lark`, *semantic analyzer* akan memeriksa:
1. **Nama rule unik:** Tidak boleh ada dua blok `rule` dengan nama sama.
2. **Kelengkapan & keunikan properti:** Setiap rule wajib memiliki tepat satu `detect`, `on`, `when`, dan `severity`. Properti `message` opsional (maksimal satu).
3. **Kesesuaian `detect` dengan `on`:** Misal `LongMethod` tidak boleh dipasang pada `on class`.
4. **Kesesuaian `on` dengan metrik di `when`:** Misal target `method` tidak boleh memakai metrik `attributes` atau `occurrences`.
5. **Validitas threshold:** Nilai threshold harus bilangan bulat positif (`> 0`).

---

## 5. Contoh Skrip DSL (Valid vs Tidak Valid)

### Contoh 1 — Valid
```text
# Konfigurasi deteksi standar proyek Python
rule long_method_default {
    detect   LongMethod
    on       method
    when     lines > 30 or params > 5
    severity warning
    message  "Method terlalu panjang atau parameter terlalu banyak"
}

rule large_class_strict {
    detect   LargeClass
    on       class
    when     lines > 200 or methods > 10 or attributes > 8
    severity error
}

rule duplicate_block {
    detect   DuplicateCode
    on       block
    when     lines >= 5 and occurrences >= 2
    severity info
}
```

### Contoh 2 — Tidak Valid (Syntax Error)
```text
rule broken_rule {
    detect   LongMethod
    on       method
    when     lines >> 30     # Error: operator '>>' tidak dikenal
    severity warning
}
```

### Contoh 3 — Tidak Valid (Semantic Error)
```text
rule mismatch_rule {
    detect   LongMethod
    on       class           # Error semantik: LongMethod harus menargetkan 'method'
    when     attributes > 5  # Error semantik: metrik 'attributes' tidak cocok untuk LongMethod
    severity warning
}
```
