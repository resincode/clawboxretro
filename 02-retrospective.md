# 02 — Retrospective Questions

20 pertanyaan yang dirancang untuk menggali kebenaran tentang sistem ini —
secara teknis, operasional, dan sebagai produk. Tidak semua perlu dijawab
sekarang. Tapi tiap pertanyaan yang belum terjawab adalah risiko yang sedang
berjalan.

Tandai tiap pertanyaan dengan status:
- `[ ]` belum dipikirkan
- `[~]` sedang dipikirkan / ada hipotesis
- `[x]` sudah ada jawaban yang cukup solid

---

## I. Fondasi & Identitas Produk

**1. [ ] Apa sebenarnya yang kamu jual?**

Apakah ini *managed hosting OpenClaw*, atau *platform untuk tim yang butuh
isolated AI dev environment*, atau *infrastruktur internal* untuk keton.id
sendiri? Jawaban ini menentukan segalanya — arsitektur, pricing, roadmap,
dan siapa yang harus didengarkan.

---

**2. [ ] Seberapa dalam kamu mau bergantung pada OpenClaw upstream?**

Kalau OpenClaw besok ganti lisensi, tutup akses public image, atau pivot
produk — berapa lama sistemmu bisa survive? Base image sudah di-pin ke
versi spesifik (2026.5.2), tapi secara arsitektur seluruh value proposition
bergantung pada binary yang kamu tidak kontrol. Apa exit strategy-mu?

---

**3. [ ] Siapa user ideal-mu, dan apa yang paling menyakitkan bagi mereka hari ini?**

User sekarang pakai pahlawan nasional sebagai nama — apakah ini tim internal,
early adopters, atau placeholder? Kalau tim internal: kapan terakhir kamu
duduk bersama mereka dan tanya "apa yang paling menyebalkan minggu ini?"
Kalau belum pernah — mulai dari situ.

---

**4. [ ] Apa yang membuat seseorang mau bayar untuk ini vs. setup sendiri?**

Isolation? Zero-ops? Domain yang bersih? Shared memory embedding? Bundling
semua tool (gh, jira, mise)? Kamu perlu tahu mana dari ini yang benar-benar
*differentiator* vs. mana yang *nice to have*. Cara tahu: tanya orang yang
sudah mencoba setup sendiri dan gagal.

---

## II. Ketahanan Teknis & Operasional

**5. [ ] Apa yang terjadi kalau host server mati jam 2 pagi?**

Semua 6 user kehilangan akses sekaligus. Tidak ada failover, tidak ada
replica, tidak ada alert. Siapa yang akan tahu? Berapa lama untuk restore?
Pertanyaan ini bukan tentang apakah ini mungkin terjadi — tapi apakah kamu
sudah menerima risiko ini secara eksplisit.

---

**6. [ ] Kalau `/srv/openclawboxes/` terhapus hari ini, berapa jam untuk pulih?**

Workspace, sessions, memory embeddings, tokens — semuanya ada di sana.
Apakah kamu pernah simulasikan recovery dari scratch? Tidak perlu sempurna,
tapi harus ada jawabannya. "Backup nanti saja" adalah utang yang bunganya
mahal.

---

**7. [ ] Siapa lagi yang bisa menjalankan sistem ini selain kamu?**

Ini *bus factor test*. Kalau kamu tidak bisa diakses 48 jam — apakah
seseorang bisa provision user baru, restart container yang crash, atau
debug gateway yang tidak mau naik? Kalau jawabannya tidak ada, itu bukan
masalah teknis, itu masalah organisasi.

---

**8. [ ] Kenapa belum ada CI/CD untuk image build?**

Setiap push image manual = potensi human error di production. Dalam satu hari
ini saja ada 2 build manual. GitHub Actions untuk build + push otomatis saat
ada perubahan di `image/` bisa dikerjakan dalam 2 jam. Apa yang sebenarnya
menghalangi?

---

**9. [ ] Sudahkah kamu stress-test shared Ollama di atas 4 concurrent users?**

6 user membuka session serentak → Ollama antri, embed serial ~2–5 detik per
user. Di angka berapa ini mulai terasa? Apakah kamu punya data, atau ini
masih asumsi? Shared infrastructure yang belum pernah diuji batas atasnya
adalah bom waktu yang tidak berbunyi sampai terlambat.

---

## III. Skalabilitas & Batas Sistem

**10. [ ] Port scheme hardcoded untuk max 100 user — apakah 100 itu target atau batas yang tidak disengaja?**

Formula `30000 + N×10` lahir dari keputusan awal yang reasonable. Tapi kalau
besok ada permintaan user ke-101, apa yang terjadi? Apakah kamu sudah punya
rencana — multi-host, redesign scheme, atau memang sengaja dibatasi 100?

---

**11. [ ] Sudahkah kamu hitung unit economics per user?**

~600MB RAM idle per user. Di server 32GB → max ~50 user. Berapa biaya
hosting per bulan untuk 50 user (server + bandwidth + domain + waktu ops)?
Berapa yang bisa/mau dibayar tiap user? Kalau belum ada angkanya, semua
diskusi tentang "scaling" masih abstrak.

---

**12. [ ] Bagaimana rollback kalau image build baru merusak semua container?**

Sekarang selalu push ke `:latest`. Kalau build 2026.5.3 besok ternyata rusak
dan semua container gagal start — apa yang kamu lakukan? Tidak ada tag
versioning pada custom image artinya rollback = rebuild dari versi lama
secara manual. Ini masalah yang murah untuk diperbaiki sekarang.

---

## IV. Pengalaman User & Product-Market Fit

**13. [ ] Kapan self-service admin menjadi keharusan, bukan nice-to-have?**

Saat ini semua operasi butuh admin: buat akun, ubah resource limit, lihat
siapa yang aktif. Ini acceptable di 6 user. Di 20 user mulai friction. Di 50
user ini bottleneck. Kamu perlu tahu di angka berapa kamu akan membangun
self-service — sebelum sampai di angka itu.

---

**14. [ ] Mengapa user punya 4 provider AI di dalam container mereka?**

Dari audit auth profiles: openai-codex, openrouter, qwen, gemini — semua
ada di container yang sama. Ini bukan masalah. Ini *signal*. Mereka sedang
mencari sesuatu yang tidak disediakan oleh satu provider. Apa yang mereka
cari? Jawaban ini mungkin adalah insight paling berharga tentang apa yang
seharusnya dibangun selanjutnya.

---

**15. [ ] Apa feedback loop formalmu dengan user sekarang?**

Ada channel khusus? Ada sesi reguler? Ada cara mereka report masalah selain
langsung chat ke kamu? Kalau belum ada — kamu tidak punya data, hanya
intuisi. Intuisi bagus untuk mulai, tapi tidak cukup untuk sustain.

---

## V. Arah Produk & Eskalasi

**16. [ ] Apakah `openclawbox` CLI layak jadi produk open-source standalone?**

Kode Go-mu bersih, terdokumentasi, dan menyelesaikan masalah nyata: provision
multi-tenant AI dev environment di atas Podman. Apakah ada tim lain yang
akan terbantu dengan ini? Kalau ya — open-source bisa jadi moat sekaligus
distribution channel. Kalau tidak — tetap internal tool yang lebih baik.

---

**17. [ ] Apakah "Box" adalah primitif infrastruktur atau antarmuka pengguna akhir?**

Kamu sudah punya: isolated environment + SSH + web gateway + persistent
storage + AI agent. Ini tidak jauh dari GitHub Codespaces atau Gitpod.
Pertanyaannya: apakah kamu mau bersaing di ruang itu (butuh modal & skala
besar), atau justru ini sebaiknya tetap jadi *infrastruktur untuk sesuatu
yang lebih dalam* — dan "sesuatu yang lebih dalam" itu yang jadi produknya?

---

**18. [ ] Apakah shared memory layer bisa jadi produk tersendiri?**

Ollama + nomic-embed-text yang dishare antar user adalah fitur yang tidak
dimiliki kompetitor sederhana. Ini bukan hanya efisiensi infrastruktur —
ini adalah fondasi untuk *team memory*: konteks yang persist lintas sesi,
lintas agent, bahkan lintas user (kalau mau). Apakah ada nilai di sini yang
cukup besar untuk di-extract menjadi lini produk sendiri?

---

**19. [ ] Infrastruktur multi-agent sudah mulai terbentuk — apakah kamu siap?**

User dewantara sudah punya 4 named agents: main, mustika, mustapa,
musdalifah. Ini bukan satu AI assistant, ini *tim AI*. Apakah
infrastrukturmu (resource limits, networking, shared memory, auth model)
dirancang untuk mendukung skenario ini? Kalau belum — apakah ini arah yang
mau kamu kejar, atau biarkan user yang figure out sendiri?

---

**20. [ ] Kalau harus memilih satu hal untuk dikerjakan dalam 90 hari ke depan — apa itu?**

Ini pertanyaan penutup yang paling sulit. Bukan karena kekurangan pilihan,
tapi karena terlalu banyak. CI/CD? Self-service admin? Backup? Multi-host?
Open-source CLI? Setiap pilihan membawa arah yang berbeda. Jawab ini setelah
membaca semua pertanyaan di atas — bukan sebelumnya.

---

## Template Jawaban

Untuk tiap pertanyaan yang sudah siap dijawab, gunakan format:

```markdown
### Jawaban: [nomor]

**Status**: [draft / solid / perlu validasi]

[Jawaban]

**Asumsi yang belum terbukti:**
- ...

**Next action:**
- ...
```
