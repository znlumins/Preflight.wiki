> Versi wiki dari [manual di situs](https://preflight.luminszn.my.id/docs). Isinya sama.

Panduan lengkap untuk memakai, menjalankan, dan mengembangkan Preflight.

Preflight mengubah ide jadi PRD, daftar fitur, dan task berurutan — di mana tiap task sudah berisi prompt siap tempel ke AI coding agent. Jalan di atas model AI gratis.

---

## Untuk pengguna

Baca ini kalau kamu mau memakai Preflight.

| | |
|---|---|
| **[1. Mulai](Mulai)** | Dari ide ke task pertama dalam lima menit |
| **[2. Memakai Preflight](Memakai-Preflight)** | Semua fitur, satu per satu |
| **[3. API key sendiri](API-key-sendiri)** | Kuota bersama, BYOK, dan batas-batasnya |
| **[4. Berbagi rencana](Berbagi-rencana)** | Menerbitkan ke tautan publik |
| **[5. Sambungkan agent](Sambungkan-agent)** | Claude Code / Cursor lewat MCP |

## Untuk pengembang

Baca ini kalau kamu mau menjalankan atau mengubah kodenya.

| | |
|---|---|
| **[6. Menjalankan lokal](Menjalankan-lokal)** | Setup, database, perintah |
| **[7. Arsitektur](Arsitektur)** | Bagaimana pipeline-nya bekerja |
| **[8. Deploy](Deploy)** | Ke produksi |
| **[9. Kalau bermasalah](Kalau-bermasalah)** | Gejala, sebab, solusi |
| **[10. Catatan keputusan](Catatan-keputusan)** | Kenapa bentuknya begini, dengan angkanya |

---

## Ringkasan sepuluh detik

```bash
git clone https://github.com/znlumins/Preflight.git
cd Preflight && npm install
cp .env.example .env.local     # isi GOOGLE_GENERATIVE_AI_API_KEY + ENCRYPTION_KEY
npm run db:push
npm run dev
```

Buka http://localhost:3000, tulis idemu, jawab lima pertanyaan. Sekitar satu menit kemudian rencananya jadi.

## Angka yang perlu kamu tahu

| | |
|---|---|
| Biaya satu rencana | ~7 request AI, ~20.000 token |
| Waktu | 40–60 detik |
| Kuota bersama | ~71 rencana/hari untuk **semua** pengunjung |
| Batas per sesi | 3 rencana/hari, 20 revisi/hari |
| Dengan API key sendiri | tanpa batas dari sisi Preflight |

Semua angka ini hasil pengukuran, bukan perkiraan. Cara mengukurnya sendiri ada di [catatan keputusan](Catatan-keputusan).

---

<sub>Disalin dari [`docs/README.md`](https://github.com/znlumins/Preflight/blob/master/docs/README.md). Ubah file itu di repo, bukan halaman ini: wiki ditulis ulang tiap sinkronisasi.</sub>
