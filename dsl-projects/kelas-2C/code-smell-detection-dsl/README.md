# Code Smell Detection DSL

> Proyek Domain-Specific Language (DSL) - Mata Kuliah **Programming Language Pragmatics (PLP)**  
> Status: **Pertemuan 1 (Inisiasi & Rancangan Awal)**

---

## 1. Identitas Proyek

- **Nama DSL:** Code Smell Detection DSL (`CSD`)
- **Nama Kelompok:** Kelompok 7
- **Anggota Kelompok:**
  - Lunaraya Zenithra Al Aulia Hudaya (`251524074`)
  - Umarwa Muhammad Shellozanof Elt (`251524092`)
- **Kelas:** 2C
- **Topik DSL:** Code Smell Detection DSL - Mengidentifikasi indikasi *code smell* seperti *Long Method*, *Large Class*, dan *Duplicate Code*.

---

## 2. Latar Belakang dan Tujuan

### Latar Belakang
Dalam pengembangan perangkat lunak, kode yang secara fungsional berjalan benar belum tentu mudah dibaca, dipelihara, atau dikembangkan lebih lanjut. Indikasi kelemahan struktur desain kode ini dikenal sebagai ***code smell*** (Fowler, 1999). Tiga jenis *code smell* yang paling umum ditemukan pada proyek berbasis OOP adalah **Long Method**, **Large Class**, dan **Duplicate Code**.

Pada praktik pengembangan sehari-hari, pemeriksaan *code smell* secara manual memakan waktu dan rentan tidak konsisten, sementara konfigurasi alat *static analysis* generik sering kali kaku atau terlalu kompleks untuk kebutuhan proyek skala kecil–menengah.

### Tujuan
Mengembangkan sebuah **Domain-Specific Language (DSL)** deklaratif berbasis Python dan Lark yang memungkinkan developer:
1. Mendefinisikan aturan deteksi *code smell* (jenis smell, target komponen kode, kondisi threshold metrik, dan tingkat *severity*) secara ringkas dan mudah dibaca manusia.
2. Memvalidasi aturan deteksi tersebut secara sintaksis (*parsing*) dan semantis (*semantic analysis*).
3. Menjalankan aturan DSL terhadap file kode sumber **Python (`.py`)** untuk melaporkan indikasi *Long Method*, *Large Class*, dan *Duplicate Code*.

---

## 3. Praktik atau Standar Acuan

- **Nama Standar/Praktik:**
  1. **Code Smells Catalog** - Martin Fowler (*Refactoring: Improving the Design of Existing Code*, edisi ke-1, 1999). Istilah *Long Method*, *Large Class*, dan *Duplicate Code* merujuk langsung pada edisi 1999 (pada edisi ke-2 tahun 2018, *Long Method* diperbarui penamaannya menjadi *Long Function*).
  2. **Clean Code Principles** - Robert C. Martin (*Clean Code: A Handbook of Agile Software Craftsmanship*, 2008).
  3. **Python Static Analysis Rulesets:**
     - **Pylint** (`R0913` *too-many-arguments*, default `5`; `R0902` *too-many-instance-attributes*, default `7`; `R0904` *too-many-public-methods*, default `20`; `R0801` *duplicate-code*, default `min-similarity-lines = 4`).
     - **SonarQube Python** (`S138` - *Functions should not have too many lines of code*, tersedia namun tidak aktif secara default).
     - **PMD CPD (Copy/Paste Detector)** - acuan konsep deteksi blok kode duplikat berurutan.
- **Sumber Referensi:**
  - Fowler, M. (1999). *Refactoring: Improving the Design of Existing Code* (1st ed.). Addison-Wesley.
  - Martin, R. C. (2008). *Clean Code: A Handbook of Agile Software Craftsmanship*. Prentice Hall.
  - Pylint Documentation. *Refactor Messages (`R0801`, `R0902`, `R0904`, `R0913`)*. https://pylint.readthedocs.io/
  - SonarSource. *SonarQube Python Rule S138*. https://rules.sonarsource.com/python/
  - PMD Documentation. *Finding copied and pasted code (CPD)*. https://docs.pmd-code.org/latest/pmd_userdocs_cpd.html
- **Ketentuan yang Digunakan:**
  - **Long Method:** Diukur dari jumlah baris fungsi/method (`lines`) dan jumlah parameter (`params`), terinspirasi dari SonarQube `S138` dan Pylint `R0913`.
  - **Large Class:** Diukur dari jumlah baris class (`lines`), jumlah method (`methods`), dan jumlah atribut (`attributes`), terinspirasi dari Pylint `R0902` & `R0904`.
  - **Duplicate Code:** Diukur dari panjang minimal blok kode berurutan (`lines`) dan jumlah kemunculan (`occurrences`), terinspirasi dari Pylint `R0801` dan PMD CPD.
  - **Catatan Angka Threshold:** Nilai seperti `lines > 30`, `lines > 200`, `methods > 10`, `attributes > 8`, dan `lines >= 5` pada contoh skrip merupakan **pilihan contoh kelompok untuk proyek Python skala kecil–menengah**. Karena setiap proyek memiliki batas wajar yang berbeda, nilai threshold tersebut sengaja tidak di-*hardcode* melainkan dibuat **dapat dikonfigurasi pengguna melalui DSL**.
- **Alasan Pemilihan Acuan:**
  Katalog Fowler (1999) memberikan definisi konseptual *code smell* yang menjadi standar industri, sementara Pylint, SonarQube (`S138`), dan PMD CPD memberikan acuan metrik kuantitatif yang relevan untuk Python dan dapat dihitung secara langsung menggunakan modul standar `ast`.

---

## 4. Rancangan DSL

- **Karakteristik:** Deklaratif, menggunakan gaya **blok terstruktur** (`rule <nama> { ... }`) agar mudah dibaca, mudah diperluas, dan mendukung pesan error yang menunjuk langsung ke properti yang bermasalah.
- **Pengguna Target:** Mahasiswa, *software developer*, dan *code reviewer* yang ingin mendefinisikan standar kualitas kode Python secara khusus sesuai kebutuhan proyeknya.
- **Ruang Lingkup:**
  - Bahasa DSL bersifat *language-agnostic* pada level sintaks aturan, sedangkan detektor (`main.py`) difokuskan untuk menganalisis file kode sumber **Python (`.py`)** melalui modul standar `ast`.
  - Mendukung 3 jenis *code smell*: `LongMethod`, `LargeClass`, dan `DuplicateCode`.
  - Mendukung ekspresi kondisi dengan operator perbandingan (`>`, `>=`, `<`, `<=`, `==`) dan operator logika (`and`, `or`, serta pengelompokan tanda kurung).
  - Mendukung 3 level *severity*: `info`, `warning`, dan `error`.

> Detail keputusan desain (Keputusan 1–5) dan contoh skrip valid/tidak valid didokumentasikan secara lengkap pada [docs/rancangan-dsl.md](docs/rancangan-dsl.md).

---

## 5. Grammar DSL

Definisi grammar DSL ditulis menggunakan format **Lark** pada file [grammar.lark](grammar.lark).

Contoh penggunaan sintaks DSL:

```text
# Aturan deteksi Long Method
rule long_method_check {
    detect   LongMethod
    on       method
    when     lines > 30 or params > 5
    severity warning
    message  "Method terlalu panjang atau memiliki terlalu banyak parameter"
}

# Aturan deteksi Large Class
rule large_class_check {
    detect   LargeClass
    on       class
    when     lines > 200 or methods > 10 or attributes > 8
    severity error
}

# Aturan deteksi Duplicate Code
rule duplicate_code_check {
    detect   DuplicateCode
    on       block
    when     lines >= 5 and occurrences >= 2
    severity warning
}
```

---

## 6. Rules dan Semantic Analysis

*(Rancangan awal - implementasi penuh dijadwalkan pada Pertemuan 2)*

Aturan validasi semantik yang akan diterapkan pada hasil parsing DSL:
1. **Kelengkapan properti wajib:** Setiap blok `rule` wajib memiliki tepat satu `detect`, `on`, `when`, dan `severity` (properti `message` bersifat opsional).
2. **Keunikan nama rule:** Tidak boleh ada dua blok `rule` dengan nama identifier yang sama dalam satu skrip.
3. **Kesesuaian `detect` ↔ `on`:**
   - `LongMethod` harus menargetkan `method`
   - `LargeClass` harus menargetkan `class`
   - `DuplicateCode` harus menargetkan `block`
4. **Kesesuaian `on` ↔ metrik pada `when`:**
   - Target `method` hanya boleh menggunakan metrik `lines`, `params`
   - Target `class` hanya boleh menggunakan metrik `lines`, `methods`, `attributes`
   - Target `block` hanya boleh menggunakan metrik `lines`, `occurrences`
5. **Validitas nilai threshold:** Nilai angka pada kondisi perbandingan harus bilangan bulat positif (`> 0`).

---

## 7. Implementasi

*(Akan dilengkapi pada Pertemuan 2)*

Implementasi akan dibangun pada `main.py` menggunakan:
- **Lark** untuk *lexing*, *parsing*, dan transformasi *parse tree* menjadi representasi aturan deteksi.
- **Semantic Validator** untuk memverifikasi seluruh aturan semantik di Bagian 6.
- **Python `ast` Detector** untuk membaca file `.py` target, mengekstrak metrik method/class/block, dan mengevaluasi aturan DSL.

---

## 8. Pengujian

*(Akan dilengkapi pada Pertemuan 2 & 3 pada folder `test_cases/`)*

---

## 9. Kesimpulan

*(Akan dilengkapi pada Pertemuan 3 setelah seluruh pengujian selesai)*

---

## 10. Referensi

1. Fowler, M. (1999). *Refactoring: Improving the Design of Existing Code* (1st ed.). Addison-Wesley Professional.
2. Martin, R. C. (2008). *Clean Code: A Handbook of Agile Software Craftsmanship*. Prentice Hall.
3. Pylint Documentation. *Refactor Messages (`R0801`, `R0902`, `R0904`, `R0913`)*. https://pylint.readthedocs.io/
4. SonarSource. *SonarQube Python Rule S138*. https://rules.sonarsource.com/python/
5. PMD Documentation. *Finding copied and pasted code (CPD)*. https://docs.pmd-code.org/latest/pmd_userdocs_cpd.html
6. Lark Parser Documentation. https://lark-parser.readthedocs.io/
7. Python Software Foundation. *`ast` - Abstract Syntax Trees*. https://docs.python.org/3/library/ast.html
