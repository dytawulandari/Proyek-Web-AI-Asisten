RS DARIKITA — Website Sederhana Rumah Sakit

Tagline: Dari Kita untuk Sesama, Wujudkan Sehat Bersama.

Aplikasi pembelajaran Pemograman WEB oleh @Dyta Wulandari_26.0.TM.560.

Ringkasan Proyek

Website statis satu file (index.html) menggunakan HTML, CSS, dan JavaScript murni yang responsif (mobile-friendly), ringan, dan siap di-host di GitHub Pages.

Fitur Utama

Identitas & Kontak Darurat: Palet merah (#C81E3A), abu muda (#F4F5F7), latar putih bersih, serta aksen merah muda (#E11D74) khusus AI Asisten (KITA). Menampilkan alamat, jam operasional (IGD 24 jam, poliklinik Senin–Sabtu 08:00–16:00 WIB), serta nomor darurat & WA dummy di header dan footer.

Daftar Layanan & Poliklinik: 8 kartu poli utama (Penyakit Dalam, Anak, Kandungan, Gigi, Jantung, Saraf, Bedah, THT) dengan tautan cepat ke jadwal dan panel KITA.

Jadwal Praktik Dokter Interaktif: Pencarian & filter berdasarkan nama dokter, hari, atau poliklinik dari dataset JSON lokal (nama_dokter, spesialisasi_poli, hari, jam_mulai, jam_selesai, kuota, status) lengkap dengan tombol Tanya KITA prefilled.

AI Asisten (KITA) 100% Lokal/Offline: Tombol mengambang di pojok kanan bawah dengan menu cepat (Penyakit Dalam, Poli Anak, Info IGD, Chat Admin WA), loading state singkat, riwayat percakapan di memori sesi, pencocokan sinonim keluhan umum untuk arahan poli tanpa mendiagnosis, serta pemisahan tegas antara JSON Jadwal Dokter dan Informasi Pelayanan.

Cara Aktivasi GitHub Pages

Unggah index.html dan README.md ke repositori GitHub Anda (branch main).

Buka tab Settings → pilih menu Pages di sidebar kiri.

Pada bagian Build and deployment → Source, pilih Deploy from a branch.

Pilih Branch: main, Folder: / (root), lalu klik Save.

Tunggu beberapa saat hingga tautan GitHub Pages aktif dan dapat diakses.

Catatan Keamanan & Data Dummy

Tanpa API Key: Tidak ada input API key, tidak ada penyimpanan kunci di localStorage, dan tidak ada panggilan fetch ke API eksternal.

Data Dummy Saja: Seluruh nama dokter, jadwal, kuota, alamat, dan nomor telepon/WhatsApp adalah data fiktif untuk keperluan demonstrasi pembelajaran. Tidak menggunakan data pasien asli atau path content://.

Non-Diagnostik: AI Asisten (KITA) hanya memberikan arahan poli awal secara hati-hati dan bukan pengganti diagnosis dokter.
