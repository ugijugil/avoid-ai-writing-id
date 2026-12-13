# Katalog pola tulisan AI dalam bahasa Indonesia

Baca file ini sampai habis sebelum mengaudit atau menulis ulang. Setiap entri adalah kandidat temuan, bukan perintah edit. Sebuah kecocokan baru menjadi temuan setelah konteks, syarat lolos, dan pengecualiannya dibaca. Temuan baru menjadi edit bila mode dan cakupan permintaan pengguna mengizinkan. Contoh pengganti di sini memberi pilihan kata, bukan fakta baru.

Pola di katalog ini disusun dari pengamatan terhadap tulisan bahasa Indonesia hasil model bahasa. Belum ada korpus atau detector yang memvalidasinya. Tingkatan kata (Tier) dan ambang di bawah adalah aturan kerja editorial, bukan hasil pengukuran frekuensi.

Daftar isi:

- A. Format dan tanda baca
- B. Artefak chatbot
- C. Pembuka, penutup, dan bingkai klise
- D. Inflasi makna dan klaim
- E. Kosakata (Tier 1A, 1B, 2, 3) dan frasa templat
- F. Struktur kalimat
- G. Kekhasan bahasa Indonesia: register, campur kode, ejaan
- H. Kapan menulis ulang dari nol
- I. Profil konteks dan matriks toleransi
- J. Profil suara dan kata ganti
- K. Mode struktur
- L. Contoh lengkap sebelum dan sesudah
- M. Kembali ke kontrak keluaran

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

## E. Kosakata dan frasa templat

Aturan tingkatan:
- Tier 1A: periksa setiap kecocokan. Kata yang menurut pengamatan sering dibaca pembaca Indonesia sebagai tanda tulisan AI.
- Tier 1B: suntingan kejelasan. Bertele-tele atau terlalu formal. Bukan bukti siapa penulisnya. Laporkan terpisah dari 1A.
- Tier 2: tandai bila dua atau lebih muncul dalam paragraf yang sama. Satu kemunculan tunggal tidak dilaporkan sebagai temuan.
- Tier 3: tandai hanya bila satu kata yang sama muncul paling sedikit `max(3, floor(jumlah_kata × 0,03))` kali.

Bentuk berimbuhan ikut dihitung (`holistik` mencakup `secara holistik`; `sinergi` mencakup `bersinergi`, `menyinergikan`), kecuali bentuk itu punya makna lain yang sah.

Kolom "Ganti" adalah pola yang ditandai. Kolom "Dengan" hanya usulan; kata di kolom itu bukan pola.

### E1. Tier 1A: penanda kuat

| Ganti | Dengan |
|---|---|
| menyelami, menyelam lebih dalam (kiasan "delve") | membahas, melihat, memeriksa |
| lanskap (kiasan: lanskap bisnis, lanskap digital) | bidang, pasar, kondisi, industri |
| ranah (untuk "realm") | bidang |
| holistik, secara holistik | menyeluruh, lengkap (atau sebut apa saja yang dicakup) |
| sinergi, bersinergi | kerja sama, saling mendukung (atau sebut hasil kerja samanya) |
| transformatif | (sebut perubahan apa) |
| seamless, mulus (pengalaman yang mulus), terintegrasi secara mulus | lancar, langsung tersambung (atau sebut langkah yang hilang) |
| game changer, mengubah permainan | (sebut apa yang berubah) |
| tonggak sejarah, tonggak penting, babak baru, era baru | (sebut apa yang terjadi) |
| revolusioner, merevolusi | (sebut perubahannya) |
| menavigasi (tantangan, kompleksitas) | menghadapi, mengatasi, menangani |
| memberdayakan (kiasan korporat) | membantu, memungkinkan, melatih |
| bukti nyata, menjadi saksi bisu | menunjukkan (atau buang) |
| garda terdepan, di garis depan | (sebut posisinya: pertama, terbesar, dengan data) |
| membuka jalan bagi, membuka pintu bagi | memungkinkan, menjadi awal |
| menjembatani kesenjangan | menghubungkan, mengurangi selisih (sebut selisih apa) |
| tak terelakkan, tak terbantahkan, tak tergantikan, tak ternilai | pasti, jelas (atau buang) |
| bernuansa, lebih bernuansa | rinci, tidak hitam-putih |
| ekosistem (kiasan non-teknis) | jaringan, pasar, komunitas |
| permadani, simfoni, harmoni (kiasan) | (sebut kombinasinya) |
| pada intinya, pada dasarnya (pembuka kalimat) | (buang, langsung nyatakan) |
| kunci utama, kunci sukses, rahasia sukses | syarat, faktor (sebut faktornya) |
| lebih dari sekadar | (nyatakan apa sebenarnya) |
| tidak kalah pentingnya | juga |
| best practice, praktik terbaik (tanpa sumber) | cara yang sudah terbukti di [sumber], standar |
| actionable, insight yang actionable | konkret, bisa langsung dikerjakan |
| impactful, berdampak besar (tanpa ukuran) | (sebut dampaknya) |

### E2. Tier 1B: suntingan kejelasan

Bukan bukti AI. Banyak penulis Indonesia memakai bentuk ini, terutama di laporan dan dokumen kantor. Laporkan sebagai saran kejelasan.

| Ganti | Dengan |
|---|---|
| melakukan pengoptimalan / optimasi | mengoptimalkan |
| melakukan pengecekan / pemeriksaan | memeriksa |
| melakukan analisis | menganalisis |
| melakukan perbaikan | memperbaiki |
| melakukan pembahasan | membahas |
| memberikan dukungan | mendukung |
| memberikan penjelasan | menjelaskan |
| memberikan kontribusi | berkontribusi, menyumbang |
| mengalami peningkatan / penurunan | naik / turun, meningkat / menurun |
| terjadi peningkatan | naik, meningkat |
| melakukan implementasi, mengimplementasikan | menerapkan, menjalankan |
| dalam rangka untuk | untuk |
| agar supaya, demi untuk | agar, untuk |
| adalah merupakan | adalah, merupakan (pilih satu) |
| sangat ... sekali | sangat ..., atau ... sekali |
| seperti ... dan lain-lain / dan sebagainya | seperti ... (tanpa dll.), atau ... dan lain-lain (tanpa seperti) |
| berbagai macam | berbagai, bermacam-macam |
| para ... -para (para peserta-peserta) | para peserta |
| berdasarkan pada | berdasarkan |
| dikarenakan oleh, disebabkan karena | karena, disebabkan oleh |
| di mana (sebagai kata penghubung) | tempat, yang, ketika, sehingga (lihat F7) |
| yang mana | yang (lihat F7) |
| dalam hal (untuk "in terms of") | (tulis ulang langsung) |

### E3. Tier 2: tandai bila bergerombol (2+ per paragraf)

| Ganti | Dengan |
|---|---|
| komprehensif | lengkap, menyeluruh |
| inovatif, inovasi (tanpa isi) | baru (sebut barunya apa) |
| optimal, maksimal | terbaik, setinggi mungkin (atau sebut angkanya) |
| solusi (untuk produk apa pun) | produk, layanan, cara, alat |
| krusial, vital, esensial, fundamental | penting, utama |
| signifikan, secara signifikan | besar, jelas (atau sebut angkanya) |
| mumpuni | memadai, kuat (atau sebut spesifikasinya) |
| mengakselerasi, akselerasi | mempercepat |
| memaksimalkan potensi | (sebut apa yang ditingkatkan) |
| mendorong (pertumbuhan, inovasi) | menaikkan, membantu |
| dinamis (dunia yang dinamis) | berubah cepat (sebut berubahnya bagaimana) |
| strategis | (sebut alasannya) |
| efektif dan efisien | cepat, hemat (pilih yang benar dan sebut ukurannya) |
| paradigma | cara pandang, pendekatan |
| kolaborasi, kolaboratif | kerja sama |
| end-to-end | dari awal sampai akhir, menyeluruh |
| terintegrasi | tersambung, menyatu |
| kokoh, tangguh, andal (untuk "robust") | stabil, jarang gagal (sebut buktinya) |
| berkelanjutan (tanpa konteks lingkungan atau jangka) | terus-menerus, jangka panjang |
| meningkatkan kualitas hidup | (sebut perbaikannya) |
| hadir dengan, hadir sebagai, menghadirkan (untuk produk) | punya, menyediakan, adalah |
| wawasan berharga | temuan, pelajaran |
| pengalaman pengguna (UX) yang lebih baik | (sebut apa yang lebih mudah) |

Pengecualian teknis: `ekosistem` (ekosistem paket npm, ekosistem Android), `end-to-end` (uji end-to-end, enkripsi end-to-end), `terintegrasi`, `optimal` (solusi optimal dalam matematika), `signifikan` (signifikan secara statistik), `andal` (reliability sebagai istilah SRE) adalah istilah sah di dokumen teknis dan tidak ditandai.

### E4. Tier 3: tandai hanya pada kepadatan tinggi

`berbagai`, `beragam`, `sejumlah`, `meningkatkan`, `memanfaatkan`, `menggunakan`, `penting`, `semakin`, `kian`, `tentunya`, `tentu saja`, `hal ini`, `tersebut`, `proses`, `secara` (secara efektif, secara menyeluruh, secara signifikan), `untuk`, `dengan`, `melalui`, `serta`.

`memanfaatkan` adalah kata Indonesia yang sangat umum. Ia hanya ditandai bila padat, atau bila dipakai sebagai terjemahan kaku dari "leverage" dalam kalimat yang lebih jelas dengan `memakai`.

### E5. Frasa templat [P1]

Kalimat yang tetap terdengar sama walau kata bendanya diganti apa saja:
- `X merupakan salah satu Y yang paling Z` → sebut posisinya bila ada data; bila tidak, `X adalah Y`.
- `Baik Anda seorang A maupun B, ...` → pilih pembaca yang sebenarnya, atau buang.
- `X bukan lagi sebuah pilihan, melainkan sebuah keharusan` → nyatakan alasannya dari sumber.
- `Kunci dari X adalah Y` → `X membutuhkan Y`.
- `Langkah besar menuju X yang lebih baik` → sebut apa yang berubah.
- `Di balik setiap X, ada Y` → buang atau nyatakan langsung.
- `Saya berkesempatan untuk ...` → `Saya ...` (`Saya mengikuti`, `Saya berbicara dengan`).
- `Hal ini menjadi bukti bahwa ...`, `Hal ini menunjukkan betapa pentingnya ...` → buang, atau sebut buktinya.

---

## F. Struktur kalimat

### F1. Korelatif dan kontras berulang [P1]

Ciri:
- `tidak hanya X, tetapi juga Y` dan `bukan hanya X, melainkan juga Y` lebih dari sekali dalam satu tulisan pendek.
- `bukan sekadar X, melainkan Y`, `lebih dari sekadar X`, `X bukan tentang A, melainkan tentang B` yang menepis anggapan yang tidak pernah diajukan siapa pun: `Ini bukan sekadar aplikasi, melainkan mitra pertumbuhan bisnis Anda.`
- Hitung mundur negasi: `Bukan soal harga. Bukan soal fitur. Ini soal kepercayaan.`
- Versi dua kalimat: `Kecepatannya bukan hal utama. Yang paling penting adalah ...`

Perbaikan: nyatakan klaim positifnya langsung. Bila klaim positif tidak ada di sumber, laporkan kontras kosongnya; jangan mengarang pembeda.

Pengecualian: koreksi harfiah (`Ini bukan timeout, melainkan koneksi yang ditolak server.`), daftar batasan spesifikasi (`tanpa dependensi, tanpa telemetri`), dan satu korelatif yang memang membawa argumen.

Catatan ejaan: pasangan baku adalah `tidak hanya ... tetapi juga`. `tidak hanya ... namun juga` lazim tetapi tidak baku. Ubah hanya di profil formal atau bila pengguna meminta perapian ejaan.

### F2. Aturan tiga yang kompulsif [P2]

Ciri: rangkaian tiga yang terlalu rapi dan berulang: `cepat, aman, dan andal`, `meningkatkan efisiensi, produktivitas, dan kolaborasi`, `inovatif, adaptif, dan kolaboratif`, berkali-kali dalam satu tulisan.

Perbaikan: pertahankan tiga bila memang ada tiga hal nyata. Jangan menambah atau membuang butir demi ritme.

### F3. Transisi berlebihan [P2]

Ciri: `Selain itu,`, `Lebih lanjut,`, `Lebih jauh lagi,`, `Di samping itu,`, `Oleh karena itu,`, `Dengan demikian,`, `Kesimpulannya,`, `Pada akhirnya,`, `Perlu dicatat bahwa`, `Penting untuk dipahami bahwa`, `Perlu diingat bahwa`, `Tidak hanya itu,`, `Yang tidak kalah penting,`, `Dalam hal ini,`, `Ketika berbicara tentang X,`, `Bagaimanapun juga,` (untuk "however"). Tanda kuatnya: hampir setiap paragraf dibuka dengan salah satunya.

Perbaikan: buang bila hubungan antarkalimat sudah jelas. Ganti dengan sambungan sederhana (`dan`, `juga`, `jadi`, `karena itu`, `tetapi`) bila perlu. `Perlu dicatat bahwa X` cukup menjadi `X`.

Catatan: `bagaimanapun` berarti "dengan cara apa pun". Sebagai terjemahan "however" ia keliru; pakai `namun` atau `akan tetapi`.

Pengecualian: `Oleh karena itu` atau `Dengan demikian` yang benar-benar menandai kesimpulan logis tetap, terutama di laporan dan dokumen hukum. Yang ditandai adalah pengulangan dan pemakaian sebagai pembuka otomatis.

### F4. Penghindaran kopula dan "merupakan" berlebihan [P2]

Ciri: kata kerja penghubung yang digelembungkan: `berperan sebagai`, `berfungsi sebagai`, `bertindak sebagai`, `hadir sebagai`, `tampil sebagai`, `menjadi sebuah`, `merupakan sebuah`. Atau `merupakan` dipakai di setiap kalimat definisi sampai berirama sama.

Perbaikan: `adalah`, `ialah`, atau kalimat tanpa kopula yang wajar dalam bahasa Indonesia (`Budi manajer proyek ini.`).

Pengecualian: `berfungsi sebagai` yang menjelaskan fungsi nyata di dokumen teknis (`Port 8080 berfungsi sebagai port admin.`). `merupakan` sendiri baku; yang ditandai penumpukannya.

### F5. Nominalisasi dan kata kerja bertele-tele [P2, kejelasan]

Lihat tabel E2. Pola umumnya: kata kerja hampa (`melakukan`, `memberikan`, `mengalami`, `terjadi`, `mengadakan`) ditambah kata benda bentukan (`pengecekan`, `peningkatan`). Ini saran kejelasan, bukan tanda AI.

Pengecualian: `surat-dinas` dan dokumen hukum sering mempertahankan nominalisasi (`pelaksanaan kegiatan`, `penyampaian laporan`) karena itu register yang diharapkan. Tandai hanya bila kalimat menjadi sulit dipahami.

### F6. Pasif beruntun dan "dapat dilakukan" [P2]

Ciri: beberapa kalimat pasif berturut-turut tanpa pelaku saat pelakunya penting: `Data akan diproses. Laporan akan dikirimkan. Persetujuan dapat dilakukan melalui sistem.` Juga `dapat dilakukan` atau `dapat digunakan` di hampir setiap kalimat.

Perbaikan: sebut pelakunya bila sumber menyebutnya (`Tim keuangan mengirim laporan setiap Jumat.`). Bila pelaku tidak ada di sumber, jangan menebak; laporkan bila ketidakjelasan itu penting.

Pengecualian: bahasa Indonesia memakai pasif secara alami dan jauh lebih sering daripada bahasa Inggris (`Surat ini ditandatangani oleh...`, `Rapat dibuka pukul 09.00`). Pasif tunggal atau pasif yang pelakunya memang tidak penting tidak ditandai. Notulen dan surat dinas sah memakai pasif.

### F7. Terjemahan harfiah dari struktur Inggris [P1 bila menumpuk, P2 tunggal]

Ciri:
- `di mana` sebagai kata penghubung yang meniru "where": `sistem di mana pengguna bisa...` → `sistem yang memungkinkan pengguna...`, `rapat di mana keputusan diambil` → `rapat tempat keputusan diambil` atau `rapat yang memutuskan`.
- `yang mana` meniru "which": `Fitur ini diluncurkan Mei, yang mana memudahkan...` → `Fitur yang diluncurkan Mei ini memudahkan...`.
- `Ini` sebagai subjek di awal banyak kalimat meniru "This ...": `Ini memungkinkan tim untuk...`, `Ini membuat proses menjadi lebih cepat`.
- `memungkinkan X untuk Y`, `membantu Anda untuk` dengan `untuk` yang tidak perlu.
- `sebuah` dan `seorang` di hampir setiap frasa benda meniru "a/an": `merupakan sebuah langkah`, `memberikan sebuah solusi`.
- `adalah sesuatu yang`, `dalam hal`, `terkait dengan`, `ketika datang ke`, `di penghujung hari` (at the end of the day), `pada titik ini` (at this point).
- Urutan `Satu hal yang perlu Anda ketahui adalah...`.

Perbaikan: ubah ke susunan Indonesia yang wajar seperti contoh di atas.

Pengecualian: `di mana` sebagai kata tanya (`Di mana rapatnya?`) dan sebagai keterangan tempat yang benar. Satu `sebuah` atau satu `Ini` tidak ditandai.

### F8. Kalimat berantai yang sangat panjang [P2]

Ciri: satu kalimat lebih dari sekitar 40 kata yang disambung `yang`, `dengan`, `sehingga`, `serta`, `dalam rangka`, sampai subjek dan predikat utamanya hilang.

Perbaikan: pecah menjadi dua atau tiga kalimat bila cakupan mengizinkan. Jangan memotong kalimat pendek menjadi serpihan demi ritme.

Pengecualian: pasal peraturan, klausul kontrak, dan diktum keputusan memang panjang dan tidak diubah tanpa permintaan khusus.

### F9. Pembuka kalimat yang seragam [P2]

Ciri: tiga kalimat atau lebih berturut-turut dibuka kata yang sama: `Hal ini...`, `Dengan...`, `Selain itu...`, `Kami...`.

Perbaikan: variasikan susunannya tanpa menambah isi.

### F10. Ritme dan panjang paragraf yang seragam [P2]

Ciri: semua paragraf tiga sampai empat kalimat dengan panjang serupa, masing-masing dibuka kalimat topik dan ditutup kalimat penegas.

Perbaikan: sesuaikan batas paragraf dengan pergantian gagasan. Laporkan bila perubahan struktur di luar cakupan.

### F11. Sinonim bergilir [P2]

Ciri: satu benda disebut dengan nama berganti-ganti dalam satu paragraf hanya untuk menghindari pengulangan: `aplikasi ini`, `platform tersebut`, `solusi inovatif ini`, `sistem kami`.

Perbaikan: pakai satu nama yang sama. Di dokumen teknis dan PRD, istilah yang berganti bisa membuat pembaca mengira ada benda yang berbeda.

### F12. Serpihan dramatis dan punchline buatan [P1]

Ciri: `Hasilnya? Luar biasa.`, `Sederhana. Cepat. Efektif.`, `Dan di situlah semuanya berubah.`, `Plot twist: ...`.

Perbaikan: gabungkan ke kalimat yang menyatakan hasilnya. Jangan pernah menambahkan pola ini saat menulis ulang.

---

## G. Kekhasan bahasa Indonesia

### G1. Register dan kata ganti yang tidak konsisten [P1]

Ciri:
- Kata ganti pembaca berganti dalam satu teks: `Anda` di paragraf satu, `kamu` di paragraf dua, `kalian` di paragraf tiga.
- Kata ganti penulis berganti: `saya`, `aku`, dan `gue` bercampur; `kami` (tidak termasuk pembaca) tertukar dengan `kita` (termasuk pembaca), misalnya perusahaan menulis ke pelanggan `Kita akan menghubungi Anda besok`.
- Kosakata baku dan santai bercampur tanpa alasan: `Dengan demikian, fitur ini bikin kerjaan jadi gampang banget.`
- Kebalikannya juga sering terjadi pada model: pesan WhatsApp atau Slack yang seharusnya santai ditulis dengan bahasa baku penuh (`Baik, saya akan segera menindaklanjuti hal tersebut.` untuk balasan ke teman satu tim).

Perbaikan: ikuti register yang paling banyak dipakai sumber, atau register yang diminta pengguna. Samakan kata ganti. `kami` untuk pihak penulis saja, `kita` bila pembaca ikut.

Pengecualian: kutipan langsung, dialog, dan pergantian register yang disengaja untuk efek (`Secara teknis bisa. Tapi jujur, ribet.`) dalam tulisan santai.

### G2. Campur kode bahasa Inggris [P2, P1 bila janggal]

Konteks: campur kode Inggris adalah bagian normal tulisan kantor Indonesia, terutama di perusahaan teknologi dan Jakarta (`deadline`, `meeting`, `follow up`, `stakeholder`, `deploy`, `release`). Ini tidak ditandai sebagai AI-isme.

Yang ditandai:
- Campur kode dalam dokumen yang registernya baku penuh (surat dinas, laporan ke instansi) bila padanan Indonesia lazim ada: `improve` → `meningkatkan`, `leverage` → `memanfaatkan`.
- Afiks hibrida di dokumen formal: `meng-improve`, `di-leverage`, `meng-handle`. Di profil `santai` dan di catatan internal tim ini wajar dan dibiarkan.
- Ketidakkonsistenan: istilah yang sama ditulis Inggris di satu tempat dan Indonesia di tempat lain (`pengguna` dan `user` bergantian).
- Istilah Inggris yang tidak dimiringkan di dokumen formal, padahal sisa dokumen memiringkan istilah asing. Ikuti gaya dokumen.

Perbaikan: samakan dengan register dan kebiasaan dokumen. Jangan menerjemahkan istilah yang sudah lazim di tim pembacanya.

### G3. Glosarium dalam kurung yang berulang [P1]

Ciri: setiap istilah diberi padanan dalam kurung, sering lebih dari sekali: `wawasan (insight)`, `pemangku kepentingan (stakeholder)`, `umpan balik (feedback)`, `kecerdasan buatan (Artificial Intelligence/AI)` di dokumen yang pembacanya sudah paham.

Perbaikan: pilih satu bentuk yang dipakai pembaca. Beri padanan dalam kurung paling banyak sekali, pada kemunculan pertama, dan hanya bila pembaca mungkin belum tahu.

Pengecualian: glosarium resmi, dokumen pemerintah yang wajib mencantumkan padanan, materi pengajaran.

### G4. Terjemahan istilah teknis yang dipaksakan [P1 di dokumen-teknis]

Ciri: istilah yang di tim teknis Indonesia dipakai dalam bahasa Inggris diterjemahkan secara harfiah: `permintaan tarik` (pull request), `cabang utama` (main branch) di tengah dokumen yang lain memakai istilah Inggris, `tumpukan teknologi` (tech stack), `pipa CI/CD`, `wadah` (container) untuk Docker.

Perbaikan: pakai istilah yang dipakai tim. Bila ragu, ikuti istilah yang sudah dipakai di bagian lain dokumen yang sama.

Pengecualian: dokumen pemerintah atau standar yang mewajibkan padanan resmi (misalnya mengikuti glosarium Badan Bahasa) tetap.

### G5. Kata sambung birokratis di luar konteks formal [P1 di luar surat-dinas, lewati di surat-dinas]

Ciri: `adapun`, `sehubungan dengan hal tersebut`, `dalam rangka`, `bahwasanya`, `berkenaan dengan`, `perihal tersebut di atas`, `demikian disampaikan`, `atas perhatiannya kami ucapkan terima kasih`, `dimohon`, `guna`, `terkait hal tersebut` muncul di unggahan LinkedIn, blog, chat tim, atau dokumen produk.

Perbaikan: ganti dengan sambungan biasa (`untuk`, `karena itu`, `soal ini`) atau buang.

Pengecualian penting: surat dinas, nota dinas, notulen resmi, surat keputusan, dokumen hukum, dokumen pemerintahan, BUMN, perbankan, dan korespondensi formal ke instansi memang memakai frasa ini. Di profil `surat-dinas` frasa ini adalah register yang benar dan tidak ditandai. Penutup seperti `Demikian surat ini kami sampaikan. Atas perhatian Bapak/Ibu, kami ucapkan terima kasih.` adalah konvensi, bukan AI-isme. Yang tetap ditandai di `surat-dinas`: penumpukan berlebihan dalam satu kalimat dan pola AI dari bagian lain (inflasi makna, atribusi kabur, artefak chatbot).

### G6. Ejaan setelah menulis ulang [P2]

Prinsip:
- Kesalahan ejaan manusia (`dimana`, `di rubah`, `kedepannya`, `merubah`, `antri`) bukan tanda AI. Model justru cenderung menulis ejaan yang benar. Jangan memakai ejaan rapi sebagai bukti apa pun.
- Perbaikan ejaan hanya dilakukan bila pengguna meminta perapian (`rapikan`, `perbaiki ejaan`, `sesuaikan EYD`) atau profilnya `surat-dinas`. Bila hanya diminta menghilangkan gaya AI, laporkan sebagai catatan, jangan ubah.
- Setelah menulis ulang, jangan memasukkan ejaan yang berbeda dari sumber. Bila sumber menulis `aktivitas`, jangan berganti ke `aktifitas`. Bila sumber memakai `di mana` terpisah, pertahankan.
- Penulisan angka, satuan, mata uang (`Rp5.000.000`, `Rp5 juta`), dan tanggal mengikuti gaya sumber.

### G7. Basa-basi email yang menggelembung [P1 di email-bisnis]

Ciri: `Semoga email ini menemukan Anda dalam keadaan sehat` (terjemahan "I hope this email finds you well"), `Saya harap Anda dalam keadaan baik`, `Saya menulis email ini untuk...`, `Izinkan saya untuk memperkenalkan diri`, `Terima kasih atas waktu dan perhatian Anda yang berharga`.

Perbaikan: buang atau pendekkan. Salam pembuka lazim Indonesia (`Selamat pagi, Pak Andi.`) tetap.

Pengecualian: `Semoga Bapak/Ibu dalam keadaan sehat` sebagai salam di email ke pihak senior atau eksternal adalah kesopanan yang lazim. Tandai hanya versi terjemahan harfiah atau bila menumpuk dengan basa-basi lain.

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
