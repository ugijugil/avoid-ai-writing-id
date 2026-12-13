# Katalog pola tulisan AI dalam bahasa Indonesia, lanjutan: profil, mode struktur, contoh

Bagian H sampai M dari katalog. Bagian A sampai D ada di [patterns-id.md](patterns-id.md), bagian E sampai G di [patterns-id-bahasa.md](patterns-id-bahasa.md). Label tingkat keparahan [P0], [P1], [P2] dan aturan kandidat-temuan-edit sama dengan di file pertama.

---

## H. Kapan menulis ulang dari nol

Lima temuan kosakata atau lebih dari beberapa kategori, tiga kategori pola atau lebih, dan struktur paragraf yang seragam bisa menjadi diagnosis struktural. Laporkan diagnosis itu. Pada perapian biasa, tetap tambal bagian yang diizinkan saja. Bangun ulang dari pokok sumber hanya bila pengguna jelas mengizinkan perubahan besar. Kepadatan pola tidak memberi izin itu dan tidak membuktikan tulisan dibuat AI.

---

## I. Profil konteks dan matriks toleransi

Bila pengguna tidak menyebut konteks, tebak dari isyarat di teks dan sebutkan profil yang dipakai bila itu memengaruhi temuan.

### Definisi profil

- `linkedin`: unggahan media sosial profesional, pendek, sering dengan tagar. Kalimat pendek dan kait diperbolehkan.
- `blog`: artikel panjang umum. Bawaan bila tidak ada isyarat lain.
- `dokumen-teknis`: PRD, spesifikasi, dokumentasi, README, panduan, runbook, catatan rilis. Kejelasan lebih penting daripada gaya. Istilah teknis dan campur kode tim dibiarkan.
- `email-bisnis`: email ke klien, atasan, investor, mitra, dan laporan internal ke tim. Ringkas dan bebas promosi kosong.
- `surat-dinas`: surat resmi, nota dinas, notulen rapat formal, surat keputusan, dokumen hukum, pemerintahan, BUMN, perbankan, laporan resmi ke instansi. Register baku yang diharapkan tidak dianggap AI-isme.
- `santai`: chat WhatsApp, Slack, Teams, catatan pribadi, balasan cepat. Hanya pola terburuk yang ditandai.

Laporan: laporan resmi untuk instansi atau direksi memakai `surat-dinas`; laporan mingguan tim memakai `email-bisnis`; laporan teknis (insiden, hasil uji) memakai `dokumen-teknis`.

### Matriks toleransi

Aturan yang tidak tercantum berlaku penuh di semua profil. `ketat` berarti periksa setiap kemunculan; `longgar` berarti tandai bila menumpuk; `lewati` berarti jangan audit kategori ini untuk profil tersebut. `sangat ketat` berarti satu kemunculan pun dilaporkan.

| Aturan | linkedin | blog | dokumen-teknis | email-bisnis | surat-dinas | santai |
|---|---|---|---|---|---|---|
| A1 Tanda pisah panjang | ketat | longgar | longgar | ketat | ketat (kecuali rentang EYD) | lewati |
| A2 Cetak tebal | longgar (1 kait) | ketat | longgar (tombol, peringatan) | ketat | ketat | lewati |
| A3 Emoji | longgar (1-2 di akhir baris) | ketat | ketat | ketat | sangat ketat | lewati |
| A4 Daftar berlebihan | lewati | ketat | lewati | longgar | lewati (butir diktum dan notulen) | lewati |
| A7 Tagar | ketat | longgar | lewati | sangat ketat | sangat ketat | lewati |
| B1 Pembuka/penutup chatbot | ketat | longgar untuk "Semoga bermanfaat" | sangat ketat | sangat ketat | sangat ketat | longgar |
| C1 Pembuka zaman/era | ketat | ketat | ketat | ketat | longgar (sambutan) | lewati |
| C4 Penutup generik | ketat | ketat | lewati | sangat ketat | lewati (penutup baku) | lewati |
| C5 Ajakan interaksi | ketat | ketat | lewati | ketat | lewati | longgar |
| D1 Inflasi signifikansi | ketat | ketat | ketat | sangat ketat | ketat | lewati |
| D2 Atribusi kabur | ketat | ketat | ketat | sangat ketat | sangat ketat | longgar |
| D4 Bahasa promosi | longgar | ketat | ketat | sangat ketat | ketat | lewati |
| D8 Ramalan berlapis keraguan | ketat | ketat | longgar ("dapat" bisa akurat) | sangat ketat | longgar (bahasa hukum) | lewati |
| E Tabel kata Tier 1A dan 2 | ketat | ketat | sebagian (lihat E3) | ketat | longgar | hanya P0 |
| E2 Tier 1B kejelasan | longgar | ketat | ketat | ketat | lewati kecuali sulit dipahami | lewati |
| F1 Korelatif/kontras berulang | ketat | ketat | ketat | ketat | longgar | lewati |
| F3 Transisi berlebihan | lewati (teks pendek) | ketat | longgar | ketat | longgar | lewati |
| F4 Kopula/"merupakan" | lewati | ketat | longgar | ketat | lewati | lewati |
| F6 Pasif beruntun | longgar | ketat | longgar | ketat | lewati | lewati |
| F7 Terjemahan harfiah | ketat | ketat | ketat | ketat | ketat | longgar |
| F8 Kalimat berantai | ketat | ketat | ketat | ketat | lewati (pasal, diktum) | lewati |
| F10 Paragraf seragam | lewati | ketat | longgar | ketat | lewati | lewati |
| G1 Register dan kata ganti | ketat | ketat | ketat | ketat | ketat | longgar |
| G2 Campur kode | lewati | longgar | lewati (istilah tim) | longgar | ketat | lewati |
| G3 Glosarium dalam kurung | ketat | ketat | ketat | ketat | longgar (padanan wajib) | lewati |
| G5 Kata sambung birokratis | ketat | ketat | ketat | longgar | lewati | ketat |
| G7 Basa-basi email | lewati | lewati | lewati | ketat | longgar | lewati |
| Mode struktur | ketat | ketat | lewati | ketat | lewati | lewati |

Catatan `santai` untuk G5: frasa birokratis di chat tim terasa janggal, jadi di sini justru ditandai. Ini salah satu tanda model yang gagal menyesuaikan register.

### Isyarat deteksi otomatis

| Isyarat | Profil |
|---|---|
| Di bawah 300 kata, ada tagar atau mention, kalimat pembuka pribadi | `linkedin` |
| Kop surat, nomor surat, `Perihal:`, `Yth.`, `Hormat kami`, dasar hukum, `Demikian ...` | `surat-dinas` |
| `Notulen`, daftar hadir, agenda, keputusan rapat | `surat-dinas` bila resmi, `email-bisnis` bila catatan tim |
| Bagian latar belakang, tujuan, ruang lingkup, user story, kriteria penerimaan, kode, API | `dokumen-teknis` |
| Salam ke nama orang (`Halo Pak Budi`, `Dear tim`), ajakan atau permintaan, tanda tangan nama | `email-bisnis` |
| Bahasa santai, singkatan chat (`yg`, `gpp`, `udh`), tanpa salam | `santai` |
| Tidak ada isyarat kuat | `blog` untuk cakupan audit, tetapi kasus perbatasan tetap penilaian |

---

## J. Profil suara dan kata ganti

Profil konteks menentukan seberapa ketat. Profil suara menentukan bunyi tulisan. Suara bersifat opsional; bila tidak diminta, ikuti suara sumber dan jangan memasang persona baru. Setiap profil dibatasi aturan "jangan pernah menyuntikkan" di SKILL.md.

- `santai`: kalimat pendek dan langsung, bahasa sehari-hari. Kata ganti mengikuti sumber (`aku`/`kamu`, atau `gue`/`lo` bila sumber memakainya). Jangan menambahkan bahasa gaul yang tidak ada di sumber. Partikel (`kok`, `sih`, `deh`, `ya`) hanya dipertahankan, tidak ditambah. Untuk blog, media sosial, komunitas.
- `profesional`: `saya` untuk penulis, `Anda` atau `Bapak/Ibu` untuk pembaca, `kami` untuk pihak penulis. Kalimat aktif bila pelakunya penting. Permintaan dibuat eksplisit. Buang keraguan kosong, pertahankan ketidakpastian nyata. Untuk LinkedIn, email bisnis, proposal.
- `teknis`: kalimat `X adalah Y` daripada `X berperan sebagai Y`. Satu istilah untuk satu konsep sepanjang dokumen. Instruksi dalam bentuk perintah (`Jalankan`, `Klik`, `Isi`) bila sumbernya prosedur. Istilah Inggris yang dipakai tim dibiarkan. Untuk PRD, dokumentasi, runbook.
- `hangat`: sapa pembaca langsung bila sumber sudah menyapa. Pertahankan ucapan terima kasih atau pengakuan yang ada, jangan menambah. Hindari empati performatif (`Saya sangat memahami perasaan Anda`). Untuk onboarding, ucapan terima kasih, umpan balik ke anggota tim.
- `lugas`: buka dengan klaim atau keputusan. Buang pengantar (`Perlu diketahui bahwa`). Jangan mengejar aturan tiga. Pertahankan penanda keraguan yang membawa makna. Untuk memo keputusan, umpan balik sulit, ringkasan eksekutif.

Pedoman kata ganti dan sapaan:
- `Anda` selalu ditulis kapital sebagai kata ganti sapaan. `Bapak/Ibu` kapital bila menyapa.
- Jangan mengganti `kamu` ke `Anda` atau sebaliknya kecuali pengguna meminta perubahan register.
- `kami` mengecualikan pembaca, `kita` menyertakan pembaca. Perusahaan yang menulis ke pelanggan memakai `kami`.
- Permintaan menghilangkan orang pertama berlaku untuk `saya`, `aku`, `kami`, dan `kita` di seluruh teks, termasuk klausa alasan dan keraguan.

Kalibrasi ke sampel: bila pengguna memberi contoh tulisannya sendiri, ikuti panjang kalimat, kata ganti, partikel, dan pilihan katanya. Jangan "menaikkan" kosakatanya.

---

## K. Mode struktur

Mode struktur hanya membaca dan melaporkan, tanpa skor, tanpa edit. Cek dulu baris "Mode struktur" di matriks; bila `lewati`, katakan dalam satu baris dan berhenti. Catatan rilis, changelog, dan panduan migrasi selalu dilewati.

Langkah:
1. Ekstrak kerangka: beri nomor setiap langkah tulisan (klaim, contoh, bukti, keberatan, belokan, rangkuman, permintaan) dengan kata-kata sumber.
2. Jalankan lima pemeriksaan:
   - Urutan: pasangan langkah yang bisa ditukar padahal tulisan menjanjikan perkembangan, dan sambungan yang dibutuhkan argumen tetapi hilang.
   - Tesis: hitung setiap pernyataan tesis atau pelajaran. Satu pernyataan awal dan satu rangkuman penutup lolos. Pengulangan tanpa fakta baru ditandai.
   - Utas: pertanyaan, janji, atau contoh yang dibuka. Tandai yang tidak pernah dituntaskan.
   - Penyimpangan: langkah yang tidak melayani tujuan utama.
   - Rujukan bernama dan kabur: hitung keduanya, daftar yang kabur (`para ahli`, `banyak perusahaan`, `riset terbaru`).
3. Penilaian: tiap temuan masalah jelas atau penilaian. Kerangka adalah sinyal tulisan, bukan bukti penulisnya.

Kembalikan tiga bagian: Kerangka, Temuan, Penilaian. Sebut profil yang dipakai, bahwa tidak ada skor, bahwa audit dilakukan model saja, dan nol putaran edit.

---

## L. Contoh lengkap sebelum dan sesudah

Konteks: `linkedin`, suara mengikuti sumber (profesional). Permintaan: "hilangkan gaya AI".

Sebelum:

> Di era digital yang serba cepat ini, transformasi digital bukan lagi sebuah pilihan, melainkan sebuah keharusan. 🚀
>
> Saya dengan bangga ingin berbagi bahwa tim kami baru saja meluncurkan dashboard pelaporan baru yang dirancang untuk memberdayakan tim penjualan secara holistik. Dashboard ini tidak hanya meningkatkan efisiensi, tetapi juga mendorong kolaborasi yang lebih bermakna di seluruh organisasi.
>
> Berbagai studi menunjukkan bahwa perusahaan yang memanfaatkan data secara optimal memiliki kinerja 3x lebih baik. Selain itu, dashboard ini terintegrasi secara mulus dengan sistem CRM yang sudah ada, yang mana memungkinkan tim untuk mengambil keputusan secara real-time.
>
> Pada akhirnya, ini adalah tonggak penting dalam perjalanan transformasi digital kami. Bagaimana dengan perusahaan Anda? Bagikan pendapat Anda di kolom komentar! 👇
>
> #TransformasiDigital #Inovasi #DataDriven #Leadership #Kolaborasi #Growth

Sesudah:

> Tim kami baru meluncurkan dashboard pelaporan untuk tim penjualan. Dashboard ini membuat kerja tim penjualan lebih efisien dan memudahkan koordinasi antartim.
>
> Dashboard ini tersambung langsung ke CRM yang sudah ada, jadi tim bisa memakai data terbaru saat mengambil keputusan.
>
> #DataDriven

Yang tidak dilakukan: tidak ada angka, nama alat, tenggat, atau pengalaman baru yang ditambahkan. Klaim efisiensi dan koordinasi tetap milik penulis dan tetap berbentuk pernyataan, tetapi dilaporkan sebagai klaim yang perlu bukti. Klaim "3x" dibuang dari teks karena atribusinya kabur, lalu dilaporkan tanpa pengganti.

Perubahan:
- C1: buang pembuka era dan kontras `bukan lagi sebuah pilihan, melainkan sebuah keharusan` (juga F1).
- A3: buang emoji.
- C6: `Saya dengan bangga ingin berbagi bahwa` → langsung ke kabarnya.
- E1: `memberdayakan ... secara holistik`, `terintegrasi secara mulus` → ganti dengan kata biasa.
- F1: `tidak hanya ... tetapi juga ...` → dua klaimnya dipertahankan dalam satu kalimat biasa; `kolaborasi yang lebih bermakna di seluruh organisasi` menjadi `koordinasi antartim`.
- D2: `Berbagai studi menunjukkan ... 3x lebih baik` dibuang dari teks dan dilaporkan.
- F3: `Selain itu`, `Pada akhirnya` dibuang.
- F7: `yang mana memungkinkan tim untuk` → `jadi tim bisa`.
- D1: `tonggak penting dalam perjalanan transformasi digital` dibuang.
- C5: ajakan komentar dibuang.
- A7: enam tagar menjadi satu.

Klaim yang perlu sumber:
- "Berbagai studi menunjukkan bahwa perusahaan yang memanfaatkan data secara optimal memiliki kinerja 3x lebih baik." Tidak ada nama studi, tahun, atau ukuran kinerja. Bila penulis punya sumbernya, tulis nama dan tautannya; bila tidak, jangan dipakai. Angka 3x tidak boleh diganti angka lain.
- "meningkatkan efisiensi" dan "mendorong kolaborasi". Tidak ada ukuran atau contoh di sumber. Penulis bisa menambahkan data (misalnya waktu penyusunan laporan sebelum dan sesudah) bila memilikinya.

Verifikasi (contoh bentuk):
- Putaran edit: 1 dari 2.
- Pemeriksaan: audit model saja; tidak ada detector, normalisasi tanda kutip manual.
- Sisa temuan: dua klaim di atas menunggu sumber.
- Alasan berhenti: tidak ada edit lain yang dibenarkan dalam cakupan.

---

## M. Kembali ke kontrak keluaran

Setelah memakai katalog ini, ikuti format keluaran di SKILL.md sesuai mode. Perapian biasa mengembalikan satu Hasil akhir, ringkasan Perubahan bila berguna, dan Verifikasi. Bagian Temuan terpisah hanya untuk audit rinci yang diminta. Temuan di bagian yang dilindungi atau yang disengaja dilaporkan di Verifikasi, dengan menyebut polanya dan alasannya dibiarkan.

Pada mode rewrite, bila setelah pengecualian tidak ada edit yang dibenarkan dan tidak ada transformasi lain yang diminta, salin sumber persis ke Hasil akhir dengan nol putaran edit. Jangan membuat perbaikan gaya opsional pada teks yang tidak perlu dibersihkan.
