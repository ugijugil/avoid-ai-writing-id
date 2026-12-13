# Panduan pasang

Skill ini satu folder berisi `SKILL.md`, `references/`, `examples/`, dan `NOTICE.md`. Pasang seluruh folder, jangan hanya `SKILL.md`: file itu memuat katalog pola dari `references/` sebelum mengaudit.

Folder harus bernama `avoid-ai-writing-id`. Beberapa alat memakai nama folder sebagai ID skill.

Lokasi di bawah dicek ke dokumentasi resmi masing-masing alat. Skill ini belum diuji langsung di Codex, OpenCode, dan Antigravity. Kalau skill tidak muncul, restart alatnya dan baca bagian "Kalau skill tidak muncul".

## Ringkasan

| Alat | Lokasi pengguna (semua proyek) | Lokasi proyek |
|---|---|---|
| Claude Code | `~/.claude/skills/avoid-ai-writing-id` | `.claude/skills/avoid-ai-writing-id` |
| OpenAI Codex | `~/.agents/skills/avoid-ai-writing-id` | `.agents/skills/avoid-ai-writing-id` |
| OpenCode | `~/.agents/skills/avoid-ai-writing-id`, `~/.claude/skills/avoid-ai-writing-id`, atau `~/.config/opencode/skills/avoid-ai-writing-id` | `.opencode/skills/`, `.agents/skills/`, atau `.claude/skills/` |
| Google Antigravity (App, CLI, IDE) | `~/.gemini/config/skills/avoid-ai-writing-id` | `.agents/skills/avoid-ai-writing-id` |

Satu salinan di `~/.agents/skills/` dibaca Codex dan OpenCode sekaligus. Antigravity membaca `~/.gemini/config/skills/` untuk lingkup pengguna, tetapi lokasi proyeknya sama (`.agents/skills/`), jadi salinan di folder proyek berlaku untuk ketiganya.

## Claude Code

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.claude/skills/avoid-ai-writing-id
```

Panggil dengan `/avoid-ai-writing-id <teks>` atau minta dengan kalimat biasa.

## OpenAI Codex

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.agents/skills/avoid-ai-writing-id
```

Untuk satu proyek saja, jalankan dari akar repositori:

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id .agents/skills/avoid-ai-writing-id
```

Codex mendeteksi perubahan skill otomatis. Kalau belum muncul, restart Codex. Folder `agents/openai.yaml` di repo ini hanya mengisi nama tampilan di aplikasi.

## OpenCode

OpenCode membaca `~/.agents/skills` dan `~/.claude/skills` sebagai lokasi kompatibilitas, jadi salinan untuk Codex atau Claude Code sudah cukup:

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.agents/skills/avoid-ai-writing-id
```

Atau pasang di lokasi bawaan OpenCode:

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.config/opencode/skills/avoid-ai-writing-id
```

OpenCode memakai nama folder sebagai ID skill. Panggil dengan menyebut `@avoid-ai-writing-id` di prompt, atau biarkan agen memuatnya lewat alat `skill` saat tugasnya cocok. Jangan memasang salinan dengan ID yang sama di dua lokasi: yang terdaftar belakangan menimpa yang lain.

## Google Antigravity

Lingkup pengguna (App, CLI, dan IDE membaca lokasi yang sama):

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id ~/.gemini/config/skills/avoid-ai-writing-id
```

Lingkup proyek, dari akar workspace:

```bash
git clone https://github.com/ugijugil/avoid-ai-writing-id .agents/skills/avoid-ai-writing-id
```

Di CLI, skill otomatis menjadi perintah `/avoid-ai-writing-id`. Kalau skill ditambahkan saat CLI berjalan, jalankan `/skills reload` atau mulai percakapan baru. Di IDE, menu Customizations di panel agen menunjukkan skill yang aktif.

Antigravity punya batas ukuran. `SKILL.md` di sini sekitar 15 KB, di bawah batas isi 24 KB. Katalog di `references/` dipecah tiga file masing-masing di bawah 22 KB supaya muat dalam satu kali baca (batas 45 KiB per pembacaan).

## Agen lain

Alat yang membaca format `SKILL.md` standar (agentskills.io) bisa memakai folder ini apa adanya. Untuk alat yang hanya menerima satu file aturan, skill ini kurang cocok karena bergantung pada tiga file katalog di `references/`.

## Kalau skill tidak muncul

- Pastikan `SKILL.md` ada langsung di dalam folder `avoid-ai-writing-id`, bukan di subfolder tambahan (kesalahan umum: `avoid-ai-writing-id/avoid-ai-writing-id/SKILL.md` setelah mengekstrak arsip).
- Restart alatnya, atau mulai percakapan baru.
- Cek daftar skill aktif lewat menu Customizations di panel agen Antigravity IDE, `agy plugin list --json` bila dipasang lewat plugin, atau pemilih skill di Codex dan OpenCode.
- Kalau memasang di dua lokasi yang sama-sama dibaca satu alat, hapus salah satunya.

## Memperbarui

```bash
git -C <folder-skill> pull
```
