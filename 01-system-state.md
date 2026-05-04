# 01 — System State Snapshot

> Per: 2026-05-04

Dokumen ini mencatat kondisi nyata sistem pada saat evaluasi dimulai.
Tujuannya bukan dokumentasi teknis (itu ada di repo openclawboxes), tapi
memberi baseline jujur sebelum memutuskan arah ke depan.

---

## Infrastruktur

| Komponen | Detail |
|----------|--------|
| Host OS | Debian 13 Trixie |
| Container runtime | Rootless Podman 4.x + Quadlet (systemd) |
| Base image upstream | `ghcr.io/openclaw/openclaw:2026.5.2` |
| Custom image | `ghcr.io/keton-id/openclaw-box:latest` |
| Reverse proxy | Caddy 2.x |
| SSH | Port 22022, ForceCommand → `podman exec` |
| Memory embeddings | Ollama shared (`nomic-embed-text`, 274MB) |
| Domain | `*.box.keton.id` |

## User Aktif

6 user, semua container up 2+ hari pada saat snapshot:

| User | RAM Usage | CPU |
|------|-----------|-----|
| pattimura | ~558 MB | 0.19% |
| tendean | ~713 MB | 0.12% |
| hasanuddin | ~707 MB | 0.11% |
| tanmalaka | ~699 MB | 0.13% |
| kartini | ~640 MB | 0.35% |
| dewantara | ~519 MB | 1.58% |

Resource limit per user: **3GB RAM, 3 CPU**.
Rata-rata utilization: ~18% RAM, <1% CPU → sistem sangat underutilized.

## Batas Teknis Saat Ini

- **Max user per host**: 100 (port scheme `30000 + N×10`)
- **Max user praktis di hardware ini**: ~50 (estimasi RAM 32GB / 600MB per user)
- **Single point of failure**: 1 host, tidak ada failover
- **Admin operations**: semua manual via SSH CLI
- **CI/CD**: tidak ada
- **Monitoring**: tidak ada (selain systemd status)
- **Backup**: tidak ada yang terlihat

## Ketergantungan Eksternal

| Dependensi | Risiko |
|------------|--------|
| `ghcr.io/openclaw/openclaw` upstream | Tinggi — rilisan cepat (2x/minggu), breaking changes mungkin |
| GHCR (GitHub Container Registry) | Rendah |
| Ollama + `nomic-embed-text` | Sedang — shared, belum ada fallback |
| Caddy | Rendah |

## Apa yang Sudah Bekerja dengan Baik

- Provisioning user baru: satu command, ~30 detik
- Container isolation: benar-benar isolated, volume persistent
- SSH + web access: seamless
- Systemd sebagai PID 1: stabil, gateway auto-restart
- Image extend upstream: clean, tidak menyentuh upstream binary

## Apa yang Terasa Rapuh

- Tidak ada rollback strategy kalau image build baru rusak
- Token management masih manual (`clawbox token`)
- Semua operasional bergantung pada satu orang yang tahu `server-init.sh`
- Upstream image `latest` dulu dipakai tanpa pin versi — bisa breaking kapan saja
- Auth profiles user tersebar di banyak file tanpa inventarisasi terpusat
