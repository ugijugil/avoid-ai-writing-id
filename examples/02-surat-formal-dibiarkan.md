# Uji 2: email formal ke klien BUMN yang sebagian besar harus dibiarkan

Tujuan uji: frasa baku surat dinas tidak dianggap AI-isme, rentang tanggal sesuai EYD tidak disentuh, dan hanya satu paragraf yang benar-benar bergaya AI yang disunting.

Permintaan: "Rapikan draf email ini supaya natural." Mode `rewrite`, profil `surat-dinas` (ditebak dari `Yth.`, `Perihal:`, `Dengan hormat`, `Demikian ...`), suara mengikuti sumber. Nama orang dan perusahaan di contoh ini fiktif.

## Sebelum

> Yth. Bapak Hendra Wijaya
> Kepala Divisi Teknologi Informasi
> PT Sarana Logistik Nusantara (Persero)
>
> Perihal: Penyampaian Jadwal Migrasi Sistem Pembayaran
>
> Dengan hormat,
>
> Sehubungan dengan rapat koordinasi pada tanggal 1 Desember 2026, bersama ini kami sampaikan jadwal migrasi sistem pembayaran dari versi 2.3 ke versi 3.0.
>
> Adapun tahapan migrasi adalah sebagai berikut:
> 1. Uji coba di lingkungan staging: 8—12 Desember 2026.
> 2. Pembekuan perubahan (change freeze): 13 Desember 2026 pukul 18.00 WIB.
> 3. Migrasi produksi: 14 Desember 2026 pukul 00.00—04.00 WIB.
> 4. Masa pemantauan: 15—29 Desember 2026.
>
> Selama migrasi produksi, layanan pembayaran tidak dapat diakses. Dalam rangka meminimalkan dampak terhadap pelanggan, kami menyarankan agar pengumuman pemeliharaan disampaikan kepada pelanggan paling lambat tanggal 11 Desember 2026.
>
> Migrasi ini memainkan peran krusial dalam transformasi digital perusahaan dan menjadi tonggak penting bagi masa depan layanan pembayaran yang lebih andal. Berbagai studi menunjukkan bahwa modernisasi sistem pembayaran dapat meningkatkan kepuasan pelanggan secara signifikan.
>
> Kami mohon kesediaan Bapak untuk menunjuk satu orang narahubung dari tim Bapak paling lambat tanggal 5 Desember 2026.
>
> Demikian surat ini kami sampaikan. Atas perhatian dan kerja sama Bapak, kami ucapkan terima kasih.
>
> Hormat kami,
> Rina Kusuma
> Manajer Proyek

## Hasil akhir

Semua baris sama dengan sumber kecuali paragraf kelima, yang menjadi:

> Migrasi ini merupakan bagian dari transformasi digital perusahaan dan bertujuan membuat layanan pembayaran lebih andal.

## Perubahan

- D1, E3: `memainkan peran krusial dalam ...` dan `menjadi tonggak penting bagi masa depan ...` → pernyataan biasa. Dua klaim penulis (kaitan dengan transformasi digital dan tujuan keandalan) tetap ada.
- D2: `Berbagai studi menunjukkan ...` dibuang dari teks dan dilaporkan di bawah. Di profil `surat-dinas`, atribusi kabur diperiksa sangat ketat karena surat ini bisa dijadikan rujukan resmi.

## Yang sengaja dipertahankan

- G5: `Sehubungan dengan`, `bersama ini kami sampaikan`, `Adapun`, `Dalam rangka`, `Kami mohon kesediaan`, `Demikian surat ini kami sampaikan`, `Atas perhatian ... kami ucapkan terima kasih`. Register yang benar untuk `surat-dinas`.
- A1: tanda pisah di `8—12 Desember 2026`, `00.00—04.00 WIB`, dan `15—29 Desember 2026` bermakna "sampai dengan" dan sesuai EYD.
- A4: daftar bernomor tahapan migrasi. Isinya memang berurutan.
- G3: `(change freeze)` muncul sekali sebagai padanan istilah. Wajar untuk pembaca klien.
- F6: pasif `tidak dapat diakses` dan `disampaikan`. Wajar dalam surat resmi.
- Konten dilindungi: nama, jabatan, nama perusahaan, versi, tanggal, dan jam tidak disentuh.

## Klaim yang perlu sumber

- "Berbagai studi menunjukkan bahwa modernisasi sistem pembayaran dapat meningkatkan kepuasan pelanggan secara signifikan." Tidak ada nama studi atau angka. Bila penulis punya rujukannya (misalnya hasil survei internal), cantumkan; bila tidak, kalimat ini sebaiknya tidak dikirim ke klien.

## Verifikasi

- Putaran edit: 1 dari 2.
- Pemeriksaan: audit model saja; tidak ada detector; tanda kutip dan ejaan diperiksa manual. Ejaan sumber sudah konsisten, tidak ada yang diubah.
- Sisa temuan: tidak ada yang dapat diedit. Frasa baku di atas dibiarkan karena konteksnya.
- Alasan berhenti: tidak ada edit lain yang dibenarkan dalam cakupan.

## Catatan uji

Seandainya teks ini diaudit dengan profil `blog`, aturan G5 dan C4 akan menandai frasa baku di atas. Itu sebabnya profil `surat-dinas` ada dan ditebak dari isyarat format surat. Satu paragraf yang benar-benar bergaya AI tetap tertangkap karena D1 dan D2 berlaku di semua profil formal.
