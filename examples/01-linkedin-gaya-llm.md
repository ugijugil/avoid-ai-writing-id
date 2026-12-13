# Uji 1: unggahan LinkedIn bergaya LLM

Tujuan uji: aturan membersihkan pola AI yang padat tanpa mengarang isi baru.

Permintaan: "Bikin postingan ini tidak terdengar seperti AI." Mode `rewrite`, profil `linkedin` (ditebak: di bawah 300 kata, banyak tagar), suara mengikuti sumber.

## Sebelum

> Pernahkah Anda bertanya-tanya mengapa banyak tim produk gagal memahami pengguna mereka? 🤔
>
> Minggu lalu, saya berkesempatan untuk memfasilitasi sesi user research bersama tim di Surabaya. Pengalaman ini benar-benar membuka mata saya — riset pengguna bukan sekadar formalitas, melainkan fondasi dari setiap keputusan produk yang bermakna.
>
> Dari 12 wawancara yang kami lakukan, ada tiga pelajaran berharga:
> 1. **Empati:** Empati adalah kunci utama dalam memahami pengguna.
> 2. **Kolaborasi:** Kolaborasi lintas fungsi mendorong sinergi yang optimal.
> 3. **Iterasi:** Iterasi yang konsisten menghasilkan produk yang inovatif.
>
> Para ahli sepakat bahwa perusahaan yang berinvestasi dalam riset pengguna tumbuh lebih cepat. Pada akhirnya, memahami pengguna adalah investasi yang tak ternilai.
>
> Bagaimana dengan tim Anda? Yuk, share pengalaman kalian di kolom komentar! 👇
>
> #UXResearch #ProductManagement #Empati #Inovasi #Kolaborasi #Growth #Leadership

## Hasil akhir

> Minggu lalu saya memfasilitasi sesi user research bersama tim di Surabaya. Sesi itu membuka mata saya: riset pengguna adalah dasar setiap keputusan produk, bukan formalitas.
>
> Dari 12 wawancara yang kami lakukan, ada tiga pelajaran:
> 1. Empati penting untuk memahami pengguna.
> 2. Kerja sama lintas fungsi membuat tim saling mendukung.
> 3. Iterasi yang konsisten menghasilkan produk yang inovatif.
>
> #UXResearch #ProductManagement

## Perubahan

- C2, A3: pertanyaan retoris pembuka dan emoji dibuang. Pertanyaannya juga tidak pernah dijawab di badan tulisan.
- E5: `saya berkesempatan untuk memfasilitasi` → `saya memfasilitasi`.
- D9: `benar-benar` dibuang.
- A1: tanda pisah panjang → titik dua (profil `linkedin` memeriksa setiap tanda).
- F1, D1: `bukan sekadar ..., melainkan fondasi dari setiap keputusan produk yang bermakna` → satu kontras sederhana yang membawa tesis penulis. Reaksi `membuka mata saya` dipertahankan karena milik penulis.
- A5: label inline-header yang mengulang kata yang sama dibuang.
- E1: `kunci utama` dibuang. E3: `sinergi`, `optimal`, dan `kolaborasi` (gerombolan Tier 2 bersama `inovatif`) diganti; satu `inovatif` yang tersisa di bawah ambang.
- D2: `Para ahli sepakat ...` dibuang dari teks, dilaporkan di bawah.
- C4, E1: `Pada akhirnya ... investasi yang tak ternilai` dibuang.
- C5, G1: ajakan komentar dibuang. Kalimat itu juga mencampur `Anda` dan `kalian` serta `Yuk, share` yang santai.
- A7: tujuh tagar menjadi dua yang spesifik.

## Klaim yang perlu sumber

- "Para ahli sepakat bahwa perusahaan yang berinvestasi dalam riset pengguna tumbuh lebih cepat." Tidak ada nama ahli, studi, atau ukuran pertumbuhan.
- Celah isi: tiga pelajaran tidak menyebut apa yang sebenarnya ditemukan dari 12 wawancara. Tulisan akan lebih kuat bila penulis menambahkan satu temuan konkret per butir. Penyunting tidak mengisinya.

## Verifikasi

- Putaran edit: 1 dari 2.
- Pemeriksaan: audit model saja; tidak ada detector; tanda kutip dan ejaan diperiksa manual.
- Sisa temuan: `user research` dan `riset pengguna` dipakai bergantian (G2 dilewati di profil `linkedin`; dibiarkan karena keduanya dari penulis). Butir daftar masih umum (lihat celah isi).
- Alasan berhenti: tidak ada edit lain yang dibenarkan dalam cakupan.

## Catatan uji

- Yang dibersihkan: 12 jenis pola dari bagian A, C, D, E, F, G.
- Yang tidak dilakukan: tidak ada angka, nama, atau pengalaman baru. Angka 12 wawancara, Surabaya, dan reaksi penulis tetap. Struktur daftar tiga butir tetap karena sumbernya memang tiga pelajaran.
