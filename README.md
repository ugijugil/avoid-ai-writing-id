# avoid-ai-writing-id

Skill untuk Claude Code yang mengaudit dan menulis ulang teks berbahasa Indonesia supaya pola khas tulisan model bahasa (AI-isme) hilang, tanpa mengubah isi, fakta, dan suara penulisnya.

Ini adaptasi dari [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) karya Conor Bronsdon (MIT). Kerangka kerjanya dipertahankan. Katalog polanya ditulis ulang untuk bahasa Indonesia, bukan diterjemahkan. Untuk teks berbahasa Inggris, pakai skill aslinya.

## Pasang

Skill ini memakai format `SKILL.md` standar, jadi bisa dipasang di Claude Code, OpenAI Codex, OpenCode, dan Google Antigravity. Contoh untuk Claude Code:

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.claude/skills/avoid-ai-writing-id
```

Lokasi untuk alat lain ada di [docs/install.md](docs/install.md). Ringkasnya, salinan di `~/.agents/skills/avoid-ai-writing-id` dibaca Codex dan OpenCode, sedangkan Antigravity memakai `~/.gemini/config/skills/avoid-ai-writing-id`. Lokasi itu dicek ke dokumentasi resmi tiap alat, tetapi skill ini baru diuji langsung di Claude Code.

Skill aktif di sesi berikutnya. Panggil dengan `/avoid-ai-writing-id <teks>` (Claude Code dan Antigravity CLI), `@avoid-ai-writing-id` (OpenCode), atau minta lewat kalimat biasa, misalnya "hilangkan gaya AI dari draf ini" atau "audit tulisan ini".

## Mode

- **rewrite** (bawaan): menandai pola, menulis ulang, lalu mengembalikan satu versi akhir beserta ringkasan perubahan dan verifikasi.
- **detect**: hanya menandai pola dan memisahkan temuan yang jelas bermasalah dari yang bergantung konteks. Teks tidak diubah.
- **edit**: menyunting file prosa langsung di tempat dengan perubahan seminimal mungkin. File kode dan konfigurasi ditolak.
- **structure**: memeriksa urutan dan alur tulisan. Hanya melaporkan temuan.

Ada profil konteks (LinkedIn, blog, dokumentasi teknis atau PRD, email bisnis, surat dinas, percakapan santai) dan profil suara (santai, profesional, teknis, hangat, lugas). Di profil `surat-dinas`, frasa baku seperti "sehubungan dengan" dan "demikian disampaikan" tidak dianggap AI-isme.

## Isi repo

- `SKILL.md`: alur kerja dan aturan penyuntingan.
- `references/`: katalog pola dalam tiga file. `patterns-id.md` (bagian A sampai D), `patterns-id-bahasa.md` (kosakata, struktur kalimat, kekhasan Indonesia), dan `patterns-id-profil.md` (profil konteks dan suara, mode struktur, contoh lengkap).
- `docs/install.md`: lokasi pasang untuk tiap alat.
- `agents/openai.yaml`: nama tampilan untuk aplikasi Codex.
- `examples/`: dua contoh, satu teks LinkedIn bergaya model bahasa yang dibersihkan, dan satu surat formal yang sebagian besar dibiarkan.
- `NOTICE.md`: atribusi dan lisensi sumber.

## Batasan

- Skill ini berbasis model saja. Tidak ada detector atau skor numerik.
- Pola Indonesia di sini disusun dari pengamatan dan belum divalidasi dengan korpus. Tingkatan kata dan ambang adalah penilaian, bukan hasil pengukuran.
- Rujukan ke EYD Edisi V ditulis dari ingatan dan belum dicek ke dokumen Badan Bahasa.
- Temuan adalah sinyal, bukan bukti. Jangan jadikan satu-satunya dasar keputusan tentang seseorang. Penulis yang memakai bahasa kedua atau gaya formal bisa memicu pola yang sama.

## Lisensi

MIT. Lihat `LICENSE` dan `NOTICE.md`.
