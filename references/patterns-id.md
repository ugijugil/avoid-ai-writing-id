# Katalog pola tulisan AI dalam bahasa Indonesia

Baca file ini sampai habis sebelum mengaudit atau menulis ulang, lalu baca dua file lanjutannya: [patterns-id-bahasa.md](patterns-id-bahasa.md) (bagian E sampai G) dan [patterns-id-profil.md](patterns-id-profil.md) (bagian H sampai M). Katalog dipecah tiga file supaya tiap file muat dibaca dalam satu kali pembacaan oleh agen mana pun. Ketiganya wajib dibaca, juga untuk pemeriksaan cepat. Setiap entri adalah kandidat temuan, bukan perintah edit. Sebuah kecocokan baru menjadi temuan setelah konteks, syarat lolos, dan pengecualiannya dibaca. Temuan baru menjadi edit bila mode dan cakupan permintaan pengguna mengizinkan. Contoh pengganti di sini memberi pilihan kata, bukan fakta baru.

Pola di katalog ini disusun dari pengamatan terhadap tulisan bahasa Indonesia hasil model bahasa. Belum ada korpus atau detector yang memvalidasinya. Tingkatan kata (Tier) dan ambang di bawah adalah aturan kerja editorial, bukan hasil pengukuran frekuensi.

Daftar isi:

- A. Format dan tanda baca
- B. Artefak chatbot
- C. Pembuka, penutup, dan bingkai klise
- D. Inflasi makna dan klaim
- E. Kosakata (Tier 1A, 1B, 2, 3) dan frasa templat (di patterns-id-bahasa.md)
- F. Struktur kalimat (di patterns-id-bahasa.md)
- G. Kekhasan bahasa Indonesia: register, campur kode, ejaan (di patterns-id-bahasa.md)
- H. Kapan menulis ulang dari nol (di patterns-id-profil.md)
- I. Profil konteks dan matriks toleransi (di patterns-id-profil.md)
- J. Profil suara dan kata ganti (di patterns-id-profil.md)
- K. Mode struktur (di patterns-id-profil.md)
- L. Contoh lengkap sebelum dan sesudah (di patterns-id-profil.md)
- M. Kembali ke kontrak keluaran (di patterns-id-profil.md)

Label tingkat keparahan dipasang di judul tiap entri: [P0] merusak kredibilitas, [P1] jelas terasa seperti AI, [P2] penghalusan gaya.

---
## A. Format dan tanda baca

### A1. Tanda pisah panjang [P2]

Ciri: tanda pisah panjang (`—`, atau pengganti `--`) dipakai untuk menyambung klausa atau memberi efek dramatis: `Solusi ini cepat — dan murah.` Dalam tulisan sehari-hari orang Indonesia tanda ini jarang dipakai. Penulis manusia lebih sering memakai koma, titik, titik dua, tanda kurung, atau tanda hubung biasa.

Perbaikan: ganti dengan koma, titik dua, tanda kurung, atau pecah jadi dua kalimat.

Ketegasan menurut profil (lihat matriks di bagian I): `linkedin` dan `email-bisnis` periksa setiap tanda; `blog` dan `dokumen-teknis` hanya tandai bila bergerombol (beberapa sambungan dalam satu paragraf, atau kalimat berturut-turut yang berporos pada tanda pisah); `santai` lewati.

Pengecualian dan yang dipertahankan:
- EYD Edisi V memang mengenal tanda pisah untuk keterangan sisipan dan untuk makna "sampai dengan" (`1945—1949`, `Jakarta—Bandung`). Rentang angka, tanggal, dan tempat seperti ini benar dan tidak ditandai.
- Daftar berbutir dengan istilah tebal di depan (`- **Istilah** — penjelasan`) adalah tipografi, bukan sambungan kalimat.
- Gaya rumah yang memakai tanda pisah dengan sengaja tetap dihormati. Yang ditandai hanya penumpukannya.
- Tanda pisah ini sinyal gaya, bukan bukti siapa penulisnya.

### A2. Cetak tebal berlebihan [P1]

Ciri: frasa-frasa tebal bertaburan di tengah paragraf, sering pada kata kunci yang tidak lebih penting dari kata di sekitarnya.

Perbaikan: buang hampir semua tebal. Paling banyak satu per bagian besar. Bila sesuatu memang penting, letakkan di awal kalimat.

Pengecualian: LinkedIn boleh memakai satu kalimat kait yang ditebalkan. Dokumen teknis boleh menebalkan nama tombol, nama menu, atau peringatan.

### A3. Emoji di judul dan di awal butir [P1]

Ciri: `## 🚀 Manfaat Utama`, `✅ Hemat waktu`, `💡 Tips:` di setiap butir.

Perbaikan: hapus dari judul dan dari dokumen kerja. Untuk unggahan media sosial, satu atau dua emoji di akhir baris masih wajar.

### A4. Daftar yang tidak perlu dan daftar bernomor yang menggelembung [P2]

Ciri: isi yang sebenarnya alur argumen dipecah jadi butir-butir; daftar "7 alasan" yang tiga butirnya mengulang hal yang sama; butir berisi frasa benda tanpa kata kerja (`Efisiensi maksimal`, `Kolaborasi optimal`, `Pengalaman pengguna yang mulus`).

Perbaikan: laporkan. Ubah jadi prosa hanya bila cakupan mengizinkan perubahan struktur. Butir frasa benda kosong diberi kata kerja dan isi dari sumber, atau dibuang.

Pengecualian: langkah-langkah, perbandingan fitur, parameter API, butir keputusan rapat, daftar tindak lanjut di notulen, dan daftar persyaratan di PRD tetap daftar.

### A5. Label inline-header [P1]

Ciri: setiap butir dibuka label tebal lalu kalimat yang mengulang labelnya: `**Kecepatan:** Kecepatan proses meningkat secara signifikan.` atau `**Efisiensi:** Sistem ini meningkatkan efisiensi.`

Perbaikan: buang label atau buang pengulangannya: `Proses berjalan lebih cepat (dari 4 menit menjadi 40 detik).` Angka hanya dimasukkan bila ada di sumber.

Pengecualian: tabel spesifikasi, glosarium, dan bagian FAQ memang memakai label.

### A6. Kapitalisasi judul [P2]

Catatan aturan: EYD Edisi V menetapkan huruf kapital pada setiap kata dalam judul buku, karangan, artikel, dan makalah, kecuali kata tugas (`di`, `ke`, `dari`, `dan`, `yang`, `untuk`, `pada`, `dengan`) yang tidak berada di awal. Jadi kapitalisasi judul gaya "Title Case" pada judul dokumen bukan kesalahan.

Yang ditandai:
- Kata tugas yang ikut dikapitalkan: `Strategi Dan Langkah Untuk Meningkatkan Penjualan`. Ini salah menurut EYD dan sering muncul karena meniru gaya judul bahasa Inggris.
- Kapitalisasi yang tidak konsisten antarbagian dalam satu dokumen.
- Setiap subjudul kecil di dokumen kerja (PRD, notulen, panduan) dibuat Title Case padahal gaya rumah atau sisa dokumen memakai huruf kapital kalimat biasa.

Perbaikan: ikuti gaya yang sudah dominan di dokumen. Bila tidak ada gaya rumah, judul dokumen mengikuti EYD dan subjudul di dokumen kerja boleh memakai kapital kalimat biasa. Jangan mengubah semua judul hanya karena selera.

### A7. Tagar menumpuk [P0 di linkedin dan email-bisnis, P2 di blog]

Ciri: lima tagar atau lebih di akhir unggahan, banyak yang generik: `#Motivasi #Sukses #Inspirasi #KarierImpian #Leadership #Growth`.

Perbaikan: sisakan nol sampai tiga tagar yang benar-benar dipakai komunitasnya.

### A8. Struktur berlebihan dan dinding teks [P2]

Ciri: jawaban pendek diberi judul, subjudul, butir, dan ringkasan; atau kebalikannya, satu paragraf raksasa tanpa jeda.

Perbaikan: sesuaikan struktur dengan panjang isi. Laporkan bila perubahan struktur di luar cakupan.

### A9. Tanda kutip dan tanda baca setelah menulis ulang [P2]

Pertahankan gaya tanda kutip sumber (lurus `"` atau melengkung `“ ”`). Bila sumber campur, ikuti yang paling banyak. Pemeriksaan ini dilakukan manual; sebutkan di Verifikasi bahwa tidak diverifikasi oleh alat.

---

## B. Artefak chatbot

### B1. Pembuka dan penutup chatbot [P0]

Ciri pembuka: `Tentu!`, `Tentu saja!`, `Baik, berikut adalah...`, `Berikut adalah draf...`, `Berikut ini beberapa poin yang dapat Anda pertimbangkan:`, `Dengan senang hati saya bantu`, `Siap!`.

Ciri penutup: `Semoga membantu!`, `Semoga bermanfaat!`, `Jangan ragu untuk bertanya jika ada hal lain`, `Apakah ada yang ingin Anda tambahkan?`, `Beri tahu saya jika Anda ingin versi yang lebih singkat`, `Saya siap membantu`.

Perbaikan: hapus seluruhnya. Mulai dari isi, akhiri di isi.

Pengecualian:
- `Semoga bermanfaat` sangat umum di blog dan artikel buatan manusia Indonesia sebagai salam penutup. Di profil `blog` dan `santai` ini penilaian, bukan temuan P0. Di dokumen kerja, email, PRD, dan laporan tetap dihapus.
- `Berikut` yang memperkenalkan lampiran atau tabel dalam email (`Berikut saya lampirkan laporan Oktober.`) adalah bahasa email biasa. Yang ditandai adalah `Berikut adalah...` yang jelas sisa jawaban chatbot di awal dokumen.
- Surat dinas memakai penutup baku (lihat G5). Itu bukan artefak chatbot.

### B2. Disclaimer batas pengetahuan dan identitas model [P0]

Ciri: `Sebagai model bahasa AI...`, `Per pembaruan terakhir saya...`, `Saya tidak memiliki akses ke data real-time`, `Meskipun informasi spesifik terbatas...`, `Perlu dicatat bahwa data ini mungkin sudah berubah`.

Perbaikan: hapus. Bila kalimat itu menutupi celah fakta, laporkan celahnya sebagai "klaim yang perlu sumber".

### B3. Placeholder tak terisi [P0]

Ciri: `[Nama Perusahaan]`, `[Tanggal]`, `[Masukkan angka]`, `{nama_klien}`, `XX%`.

Perbaikan: jangan diisi dengan tebakan. Laporkan sebagai celah yang harus diisi penulis.

### B4. Kebocoran sitasi dan parameter URL [P0]

Ciri: `【4†sumber】`, `[1]` yang tidak merujuk ke daftar apa pun, `turn0search3`, `utm_source=chatgpt.com` di URL.

Perbaikan: buang penanda yang bocor. Parameter pelacak alat AI boleh dibuang dari URL; sisa URL tidak diubah.

### B5. Sanjungan dan empati performatif [P0 di pembuka, P1 di tempat lain]

Ciri: `Pertanyaan yang sangat bagus!`, `Ide yang luar biasa!`, `Anda benar sekali!`, `Saya sangat memahami perasaan Anda`, `Terima kasih atas pertanyaan yang menarik ini`.

Perbaikan: hapus. Dalam balasan layanan pelanggan, ganti empati generik dengan pengakuan yang spesifik bila sumbernya menyebut masalahnya.

### B6. Meta-narasi dan ajakan "mari kita" [P1]

Ciri: `Dalam artikel ini, kita akan membahas...`, `Mari kita selami lebih dalam`, `Mari kita bedah satu per satu`, `Mari kita lihat lebih dekat`, `Pada bagian ini, kita akan mengeksplorasi...`, `Tanpa basa-basi lagi`.

Perbaikan: langsung ke isi.

Pengecualian: `Mari` yang benar-benar mengajak bertindak (`Mari kita mulai rapat sekarang` dalam notulen, `Mari ikut donor darah` dalam pengumuman) tetap.

---

## C. Pembuka, penutup, dan bingkai klise

### C1. Pembuka zaman dan era [P1]

Ciri: `Di era digital yang serba cepat ini`, `Di tengah pesatnya perkembangan teknologi`, `Seiring dengan perkembangan zaman`, `Dalam lanskap bisnis yang terus berkembang`, `Di dunia yang semakin terhubung`, `Era disrupsi seperti sekarang`, `Tidak dapat dimungkiri bahwa`, `Tak bisa dipungkiri`.

Perbaikan: hapus kalimat pembukanya dan mulai dari pokok. Bila konteks waktunya penting, sebut yang spesifik dari sumber (`Sejak Maret, volume pesanan naik dua kali lipat.`).

Pengecualian: esai pelajar dan sambutan resmi memakai pembuka semacam ini secara konvensional. Di `surat-dinas` dan sambutan, tandai hanya bila menumpuk.

### C2. Pertanyaan retoris pembuka [P1]

Ciri: `Pernahkah Anda merasa...?`, `Apakah Anda tahu bahwa...?`, `Pernahkah Anda bertanya-tanya mengapa...?`, atau dua sampai tiga pertanyaan berturut-turut sebelum isi.

Perbaikan: ganti dengan pernyataan pokok. Satu pertanyaan kait di LinkedIn masih dapat diterima.

### C3. Skenario "Bayangkan..." [P1]

Ciri: `Bayangkan jika setiap proses berjalan otomatis...`, `Bayangkan sebuah dunia di mana...`.

Perbaikan: buang bingkainya, pertahankan klaimnya pada tingkat keyakinan yang sama.

Pengecualian: contoh pengajaran (`Bayangkan Anda punya tabel berisi sejuta baris`) yang langsung menunjuk ke contoh konkret tetap.

### C4. Penutup generik [P2, P1 di email-bisnis]

Ciri: `Pada akhirnya, ...`, `Kesimpulannya, ...` untuk teks pendek, `Masa depan ... terlihat cerah`, `Hanya waktu yang akan menjawab`, `Satu hal yang pasti: ...`, `Mari bersama-sama membangun ... yang lebih baik`, `Dengan langkah yang tepat, ... bukan lagi sekadar mimpi`, `Perjalanan masih panjang`.

Perbaikan: hapus. Bila sumber punya penutup yang spesifik (keputusan, tenggat, langkah berikut), akhiri dengan itu.

Pengecualian: kesimpulan yang memang diminta format (bab kesimpulan laporan, `Kesimpulan` di notulen) tetap, asalkan isinya bukan pengulangan kosong.

### C5. Ajakan interaksi dan penutup dukungan sosial [P1]

Ciri: `Bagaimana pendapat Anda? Tulis di kolom komentar!`, `Setuju? Bagikan ke rekan Anda`, `Simpan postingan ini agar tidak lupa`, `Tag teman yang perlu membaca ini`, `Wajib baca!`, `Terima kasih nanti`.

Perbaikan: hapus, atau ganti dengan satu pertanyaan spesifik yang memang berasal dari isi sumber.

### C6. Pengumuman gaya LinkedIn [P1]

Ciri: `Dengan penuh rasa syukur dan bangga, saya ingin mengumumkan bahwa...`, `Saya sangat antusias untuk berbagi kabar...`, `Perjalanan ini tidak mudah, tetapi...`, `Satu hal yang saya pelajari: ...`, `Dan itu mengubah segalanya.`

Perbaikan: sebut kabarnya langsung (`Mulai Senin saya bergabung dengan tim data di PT X.`). Rasa syukur dan terima kasih yang ada di sumber boleh tetap, cukup satu kali dan spesifik kepada siapa.

---

## D. Inflasi makna dan klaim

### D1. Inflasi signifikansi [P0 untuk peristiwa rutin, P1 lainnya]

Ciri: `memainkan peran penting/krusial/vital dalam...`, `merupakan fondasi utama`, `menjadi tonggak sejarah`, `menandai babak baru`, `membuka lembaran baru`, `menjadi game changer`, `langkah strategis`, `momentum penting`, `sangat penting untuk`, `tidak dapat dipisahkan dari`, `menjadi kunci utama keberhasilan`.

Perbaikan: sebut apa yang terjadi. Bila kalimat masih utuh setelah klausa penggelembungnya dibuang, buang.

Pengecualian: klaim penting yang didukung sumber (`Peraturan ini menggantikan tiga peraturan menteri sekaligus.`) tetap.

### D2. Atribusi kabur [P0]

Ciri: `Para ahli percaya...`, `Berbagai studi menunjukkan...`, `Penelitian membuktikan...`, `Banyak pihak menilai...`, `Menurut para pakar...`, `Data menunjukkan...` tanpa data, `Survei terbaru mengungkapkan...` tanpa nama survei.

Perbaikan: bila sumber atau pengguna menyebut siapa, tulis namanya. Bila tidak, jangan mengarang ahli, studi, angka, atau tahun. Pilih salah satu: tandai sebagai "klaim yang perlu sumber", atau buang klaimnya bila cakupan mengizinkan. Jangan mengubah klaim berattribusi menjadi pernyataan penulis hanya dengan membuang `para ahli percaya`.

### D3. Validasi pihak ketiga yang kabur [P1]

Ciri: `terbukti efektif`, `telah diakui banyak pihak`, `dipercaya ribuan pelanggan`, `mendapat respons positif dari berbagai kalangan`, `diliput berbagai media nasional`.

Perbaikan: sama dengan D2. Validasi yang spesifik dan bisa dicek (`tersertifikasi ISO 27001 sejak 2023`) tidak ditandai.

### D4. Bahasa promosi brosur [P1]

Ciri: `terletak strategis di jantung kota`, `surga tersembunyi`, `permata tersembunyi`, `memanjakan mata`, `pengalaman tak terlupakan`, `destinasi wajib`, `ekosistem yang berkembang pesat`, `hadir untuk menjawab kebutuhan Anda`, `solusi tepat untuk Anda`, `kualitas terbaik dengan harga terjangkau`.

Perbaikan: deskripsi datar yang berasal dari sumber (alamat, jarak, jumlah, fitur). Tanpa pengganti konkret, buang pengubahnya.

Pengecualian: materi pemasaran memang menjual. Di `linkedin` ketegasannya dilonggarkan; di `email-bisnis` untuk investor atau klien diperketat.

### D5. Janji tanpa kompromi [P1]

Ciri: `tanpa mengorbankan kualitas`, `tanpa mengurangi keamanan`, `lebih cepat tanpa kehilangan akurasi`, `tanpa ribet`.

Perbaikan: sebut biaya yang dihindari dan caranya bila sumber memberikannya; bila tidak, buang klausanya.

Pengecualian: objek konkret (`tanpa kehilangan data karena antrean disimpan ke disk`), dan klausul kontrak atau peraturan yang memang literal.

### D6. Tantangan formulaik [P1]

Ciri: `Meski menghadapi berbagai tantangan, ... tetap mampu bertahan`, `Di tengah berbagai tantangan, ... terus berinovasi`.

Perbaikan: sebut tantangan dan tanggapannya bila ada di sumber; bila tidak, buang atau tandai.

### D7. Analisis dangkal di ekor kalimat [P1]

Ciri: klausa di akhir kalimat yang memberi tafsiran makna tanpa isi: `..., yang mencerminkan komitmen perusahaan terhadap keberlanjutan`, `..., sehingga menunjukkan pentingnya kolaborasi`, `..., menegaskan posisinya sebagai pemimpin pasar`, `Hal ini menjadi bukti nyata bahwa...`, `Hal ini mencerminkan...`.

Perbaikan: potong ekornya, atau ganti dengan akibat konkret dari sumber.

Pengecualian: ekor yang menyebut akibat nyata (`..., sehingga dua pekerja tidak pernah mengambil tugas yang sama`) tetap.

### D8. Ramalan berlapis keraguan [P1]

Ciri: `berpotensi dapat meningkatkan`, `mungkin saja akan`, `bisa jadi berpotensi`, `diharapkan dapat berkontribusi`, `memiliki potensi untuk dapat`.

Perbaikan: sisakan satu penanda keraguan yang sesuai sumber (`dapat meningkatkan` atau `mungkin meningkatkan`). Bila tingkat keyakinannya tidak jelas dan penting, tanyakan.

Pengecualian: dokumen teknis dan hukum sering membutuhkan `dapat` atau `berpotensi` sebagai batasan yang akurat. Satu penanda yang membawa makna tidak dibuang.

### D9. Penguat kosong dan inflasi "nyata" [P1]

Ciri: `benar-benar`, `sungguh`, `sangat-sangat`, `betul-betul`, `secara nyata`, `dampak nyata`, `solusi nyata`, `nilai nyata`, `sejati`, `yang sesungguhnya`, `jujur saja`, `perlu digarisbawahi`.

Perbaikan: buang penguatnya, nyatakan faktanya.

Pengecualian: `nyata` yang berarti faktual atau kebalikan dari simulasi (`data nyata dari produksi`, `uji di perangkat nyata`) tetap.

### D10. Kejujuran yang dinarasikan [P1]

Ciri: `Jujur saja, ...`, `Terus terang, ...`, `Mari kita jujur`, `Saya lebih baik menyampaikan ini sekarang daripada Anda mengetahuinya nanti`, `Demi transparansi penuh, ...`.

Perbaikan: buang bingkainya, sampaikan isinya.

Pengecualian: dalam percakapan santai atau umpan balik yang memang sulit, `terus terang` yang ditulis penulis sendiri bisa wajar. Jangan pernah menambahkannya.

### D11. Aforisme dan kiasan yang menggantikan pernyataan biasa [P2]

Ciri: `Data adalah minyak baru`, `Kepercayaan adalah mata uang bisnis`, `Kolaborasi adalah jantung inovasi`, `menjadi kompas`, `menjadi jembatan`, `menjadi napas organisasi`, `menenun cerita`, `merajut kebersamaan`, `mengukir prestasi`.

Perbaikan: bila ada frasa harfiah yang lebih tepat, pakai itu. Bila sumber tidak menjelaskan arti kiasannya, tandai celahnya.

Pengecualian: esai, kolom, pidato, sastra, idiom mapan dalam register santai, dan kutipan.

---
