# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Perangkat desa pengelola PBB-P2, operator administrasi pajak desa, dan kolektor wilayah (dusun/RW/RT) yang mengelola penetapan, realisasi pembayaran, pemetaan wajib pajak, dan penagihan tahunan di lingkungan kerja desktop maupun perangkat seluler.

## Product Purpose
Menyediakan aplikasi administrasi dan rekapitulasi Pajak Bumi dan Bangunan Perdesaan dan Perkotaan (PBB-P2) tingkat desa yang praktis, terstruktur, dan siap pakai tanpa memerlukan server basis data atau instalasi rumit. Keberhasilan berarti petugas desa dapat mengimpor ketetapan dan snapshot pembayaran BPPKAD berkali-kali, memetakan NOP ke Subjek Pajak, memantau capaian kolektor dan wilayah, serta menerbitkan surat tagihan dan laporan dengan cepat dan akurat.

## Positioning
Aplikasi web file tunggal (`index.html`) tanpa backend (*zero-server*, berbasis `localStorage` dengan backup/restore JSON) yang tetap portabel dijalankan langsung dari file lokal, NAS desa, maupun static hosting di balik akses terautentikasi seperti Cloudflare Access.

## Operating Context
- Alur kerja inti: pengisian identitas desa di Pengaturan → import **Ketetapan** sebagai master tahun berjalan → import **Kolektor** → import **Pembayaran** kumulatif BPPKAD berulang kali tanpa mengunggah ulang ketetapan → pemantauan Dashboard, Komparasi, Laporan, dan Pusat Penagihan (WhatsApp & Surat Tagihan ber-QR) → backup JSON berkala.
- Data disimpan lokal pada `localStorage` browser berdasarkan origin dan perangkat; perpindahan antarperangkat mengandalkan ekspor/impor JSON.
- Lingkungan penggunaan mencakup desktop kantor desa (tabel padat, cetak surat, grafik) dan perangkat seluler kolektor di lapangan (navigasi bawah, modal responsif).

## Capabilities and Constraints
- **Platform & Arsitektur:** Aplikasi web murni file tunggal (`index.html`) dengan Tailwind CSS CDN, Chart.js, SheetJS, Font Awesome, dan vanilla JavaScript. Tidak ada backend API atau sinkronisasi otomatis ke NAS/server.
- **Terminologi Domain (`id-ID`):** Pertahankan istilah resmi administrasi PBB-P2 Indonesia (NOP, SPPT, Ketetapan, Realisasi, Tunggakan, Subjek Pajak, Kolektor, Dusun/RT/RW, BPPKAD, Surat Tagihan).
- **Keamanan & Privasi:** Data wajib pajak sensitif hanya berada di `localStorage` perangkat; tindakan destruktif (kosongkan/hapus massal) mewajibkan konfirmasi dan/atau backup JSON terlebih dahulu.
- **Dependensi Eksternal:** Versi CDN memerlukan koneksi internet saat memuat library pihak ketiga.

## Brand Commitments
- **Nama produk:** SIP-PBB Desa (`Sistem Pengelolaan & Rekapitulasi Realisasi PBB-P2`).
- **Identitas lokal:** Nama desa, tahun pajak, dan informasi kop surat dikonfigurasi oleh admin desa pada menu Pengaturan.
- **Aset:** `favicon.ico`, `favicon.png`, dan halaman aplikasi utama `index.html`.

## Evidence on Hand
- Implementasi lengkap pada `index.html` (Dashboard, Kolektor, Master NOP, Komparasi, Laporan, Riwayat, Import, Subjek Pajak, Pengaturan, Pusat Penagihan WA & Surat Tagihan).
- Dokumentasi penggunaan, alur import, keamanan, dan penyimpanan pada `README.md`.
- Data contoh/demo bawaan untuk demonstrasi saat data lokal masih kosong (tidak ada testimoni eksternal, benchmark, atau klaim kepatuhan yang tidak terverifikasi).

## Product Principles
1. **Lokal dan portabel:** Seluruh fitur utama harus berjalan andal di browser tanpa ketergantungan backend atau proses build.
2. **Alur kerja aman terhadap kesalahan:** Import pembayaran bersifat kumulatif tanpa merusak master ketetapan, dan aksi penghapusan data terlindungi konfirmasi serta backup JSON.
3. **Keterbacaan lintas perangkat:** Tabel, grafik, modal, dan navigasi tetap jelas dan nyaman dipakai di desktop maupun layar seluler.
4. **Umpan balik state yang jelas tanpa mengorbankan kenyamanan:** Indikator fokus, status aktif, hasil aksi, dan perubahan halaman harus selalu terbaca di semua mode aksesibilitas.

## Accessibility & Inclusion
- Bahasa antarmuka utama Indonesia (`lang="id"`).
- Dukungan penuh `prefers-reduced-motion: reduce`: hentikan animasi dekoratif berulang dan gerak spasial sambil mempertahankan transisi non-spasial singkat untuk fokus, status terpilih, tab, modal, dan notifikasi.
- Keterbacaan tinggi dan navigasi ramah keyboard (`focus-visible`, `role="tablist"`, `aria-selected`, `aria-live` pada toast) di desktop dan mobile.
