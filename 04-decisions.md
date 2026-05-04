# 04 — Decision Log

Log keputusan penting beserta reasoning-nya. Tujuan: supaya 6 bulan dari
sekarang kita masih ingat *kenapa* sesuatu diputuskan, bukan hanya *apa*
yang diputuskan.

Format per entry:

```
## [YYYY-MM-DD] Judul Keputusan

**Konteks**: Situasi yang memaksa keputusan ini.
**Pilihan yang dipertimbangkan**: Apa saja opsinya.
**Keputusan**: Yang dipilih.
**Reasoning**: Kenapa ini yang dipilih.
**Trade-off yang diterima**: Apa yang dikorbankan.
**Review date**: Kapan keputusan ini perlu dievaluasi ulang.
```

---

## [2026-05-04] Pin base image ke versi spesifik (2026.5.2)

**Konteks**: Containerfile sebelumnya menggunakan `FROM ghcr.io/openclaw/openclaw:latest`.
Upstream openclaw rilisan 2–3x seminggu. Tanpa pin versi, setiap `image build`
bisa menarik breaking changes tanpa diketahui.

**Pilihan yang dipertimbangkan**:
1. Tetap pakai `:latest` — simple, selalu dapat fitur terbaru
2. Pin ke versi spesifik — lebih aman, butuh proses upgrade manual

**Keputusan**: Pin ke `2026.5.2` (versi stable terbaru di 2026.05.x saat evaluasi).

**Reasoning**: Sistem ini dipakai user aktif. Breaking change dari upstream
yang tidak disadari bisa merusak semua container sekaligus. Nilai stabilitas
> nilai automatic updates.

**Trade-off yang diterima**: Harus secara sadar upgrade base image — tidak
otomatis dapat patch keamanan atau fitur baru.

**Review date**: Setiap ada rilis `2026.05.x` baru, atau minimal setiap 2 minggu.

---

<!-- Entry berikutnya di bawah ini -->
