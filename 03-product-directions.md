# 03 — Arah Produk & Lini Baru

Dokumen ini bukan roadmap. Ini adalah peta kemungkinan — ruang eksplorasi
sebelum memutuskan mana yang layak dikejar.

Tiap arah dinilai dari 3 dimensi:
- **Effort**: seberapa besar investasi untuk validasi awal
- **Signal**: seberapa banyak kita sudah tahu ini ada demand-nya
- **Leverage**: seberapa banyak ini memanfaatkan yang sudah ada

---

## Arah 1 — Perbaiki Fondasi (Bukan Produk Baru)

**Apa**: CI/CD + versioned image tags + basic monitoring + backup otomatis.

**Kenapa ini dulu**: Semua arah lain di bawah ini tidak sustainable kalau
fondasi rapuh. Satu host down = semua user hilang. Tidak ada CI/CD = setiap
deploy adalah momen ketegangan.

**Effort**: Rendah (1–2 minggu)
**Signal**: Tidak perlu validasi — ini jelas dibutuhkan
**Leverage**: Tinggi — semua arah lain bergantung pada ini

**Langkah konkrit**:
- GitHub Actions: build + push `ghcr.io/keton-id/openclaw-box:<tag>` otomatis
- Image tagging: `:2026.5.2-box.1`, bukan selalu `:latest`
- Cron backup `/srv/openclawboxes/` ke object storage (Cloudflare R2 / Backblaze)
- Uptime monitoring sederhana (UptimeRobot atau self-hosted)

---

## Arah 2 — Self-Service Admin Panel

**Apa**: Web UI atau REST API untuk provisioning user, melihat status
container, restart, dan melihat usage — tanpa perlu SSH ke host.

**Kenapa menarik**: Saat ini semua operasi butuh akses SSH dan pengetahuan
tentang `openclawbox` CLI. Ini bottleneck yang akan terasa makin parah seiring
pertumbuhan user.

**Effort**: Sedang (2–4 minggu untuk MVP)
**Signal**: Sedang — ada friction nyata, tapi user sekarang masih bisa toleransi
**Leverage**: Sedang — butuh komponen baru, tapi core logic sudah ada di Go CLI

**Langkah konkrit**:
- Expose `openclawbox` sebagai HTTP API (tambah subcommand `server`)
- Endpoint minimal: `GET /users`, `POST /users`, `DELETE /users/:name`,
  `POST /users/:name/restart`
- Auth admin via token statik atau mTLS
- UI opsional — API saja sudah cukup untuk fase awal

---

## Arah 3 — `openclawbox` sebagai Open-Source Product

**Apa**: Publish `keton-id/openclawbox` sebagai project open-source yang bisa
dipakai tim lain untuk setup infrastruktur serupa di server mereka sendiri.

**Kenapa menarik**: Kode sudah bersih dan terdokumentasi. Masalah yang
dipecahkan (multi-tenant AI dev environment di atas Podman) adalah masalah
nyata yang dihadapi lebih dari satu tim. Open-source bisa jadi distribution
channel yang murah.

**Effort**: Rendah untuk publish, Sedang untuk maintain komunitas
**Signal**: Belum ada validasi eksternal — ini yang paling perlu diuji dulu
**Leverage**: Tinggi — tidak butuh infrastruktur baru, hanya repositioning

**Risiko utama**: Menjadi maintainer open-source butuh bandwidth tersendiri.
Jangan publish kalau belum siap menerima issues dan PRs dari orang yang tidak
kenal codebase-mu.

**Langkah validasi**: Posting di 1–2 komunitas relevan (r/selfhosted,
Hacker News Show HN, atau komunitas OpenClaw) dan lihat apakah ada resonansi
sebelum invest lebih jauh.

---

## Arah 4 — Managed Service (Box as a Service)

**Apa**: Orang bisa daftar, bayar, dan langsung dapat Box mereka sendiri —
tanpa perlu setup server, tanpa perlu tahu Podman.

**Kenapa menarik**: Ini adalah natural evolution dari apa yang sudah ada.
Infrastrukturnya sudah ada. Yang kurang adalah: payment, self-service signup,
dan multi-host.

**Effort**: Tinggi (butuh payment integration, multi-host orchestration,
support pipeline)
**Signal**: Belum terbukti secara komersial di segmen ini
**Leverage**: Tinggi — semua yang sudah dibangun menjadi fondasi

**Pertanyaan kritis sebelum kejar ini**:
- Apakah ada orang yang mau bayar berapa untuk managed OpenClaw environment?
- Berapa biaya per user (server + ops + support) vs. willingness to pay?
- Bagaimana differentiate dari "beli VPS + install sendiri"?

**Jangan kejar ini** sebelum ada ≥5 orang non-kenal yang bilang mereka mau bayar.

---

## Arah 5 — Team Memory Layer

**Apa**: Extract shared Ollama embedding infrastructure menjadi *team memory
service* — context yang persist lintas sesi, lintas agent, dan opsional
lintas user dalam satu tim.

**Kenapa menarik**: Ini adalah differentiator yang tidak dimiliki kompetitor
sederhana. Memory yang persist antar sesi adalah salah satu hal yang paling
dicari pengguna AI agent. Kalau bisa di-abstract menjadi service yang bisa
di-attach ke agent manapun (bukan hanya OpenClaw), ini punya TAM yang lebih
besar.

**Effort**: Tinggi — butuh API design baru, auth model baru, dan mungkin
infrastruktur terpisah
**Signal**: Kuat di level masalah, lemah di level validasi solusi
**Leverage**: Sedang — Ollama stack sudah ada, tapi butuh lapisan baru di atasnya

**Langkah eksplorasi**:
- Definisikan apa artinya "team memory" secara konkrit untuk user sekarang
- Apakah mereka sudah mencoba share context antar agent? Apa friction-nya?
- Apakah mereka mau membayar terpisah untuk ini, atau ini harus bundled?

---

## Arah 6 — Multi-Agent Infrastructure

**Apa**: Infrastruktur yang secara eksplisit mendukung *tim AI* di dalam satu
Box — multiple named agents dengan resource allocation, communication channel,
dan shared memory yang terstruktur.

**Kenapa menarik**: User sudah organically membuat setup ini (4 named agents
dalam 1 container). Tapi infrastrukturnya tidak dirancang untuk itu — resource
limits, networking, dan auth masih diasumsikan single-agent.

**Effort**: Tinggi
**Signal**: Kuat dari observasi perilaku user, belum ada validasi intentional
**Leverage**: Sedang — butuh rethink arsitektur container dan resource model

**Pertanyaan yang harus dijawab dulu**:
- Apakah user sengaja membangun multi-agent, atau ini side effect?
- Apa yang tidak bisa mereka lakukan sekarang karena infrastruktur belum support?
- Apakah ini masalah yang cukup besar untuk justify arsitektur baru?

---

## Matriks Prioritas

| Arah | Effort | Signal | Leverage | Rekomendasi |
|------|--------|--------|----------|-------------|
| 1. Fondasi | Rendah | Jelas | Tinggi | **Kerjakan dulu** |
| 2. Self-Service API | Sedang | Sedang | Sedang | Setelah fondasi solid |
| 3. Open-Source | Rendah | Belum tahu | Tinggi | Validasi dulu, murah |
| 4. Managed Service | Tinggi | Belum terbukti | Tinggi | Jangan dulu |
| 5. Team Memory | Tinggi | Kuat di masalah | Sedang | Eksplorasi paralel |
| 6. Multi-Agent Infra | Tinggi | Kuat dari observasi | Sedang | Riset dulu |

---

## Pertanyaan Pemandu untuk Dokumen Ini

Sebelum memilih arah, jawab 3 pertanyaan ini:

1. **Apa yang user paling kesakitan hari ini** (bukan yang paling menarik secara teknis)?
2. **Apa yang bisa divalidasi dalam 2 minggu** tanpa membangun apapun?
3. **Kalau hanya punya 1 developer selama 90 hari** — mana yang menghasilkan
   paling banyak learning tentang apakah ini bisa jadi bisnis?
