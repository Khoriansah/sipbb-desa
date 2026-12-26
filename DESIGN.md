---
name: SIP-PBB Desa
description: Buku Besar Digital Desa yang jernih, padat, dan tegas untuk pengelolaan pajak PBB-P2 tingkat desa.
colors:
  civic-blue: "#2563eb"
  civic-blue-deep: "#1d4ed8"
  civic-blue-tint: "#eff6ff"
  realization-emerald: "#059669"
  realization-emerald-soft: "#10b981"
  realization-emerald-tint: "#ecfdf5"
  arrears-rose: "#e11d48"
  arrears-rose-tint: "#fff1f2"
  warning-amber: "#d97706"
  warning-amber-tint: "#fffbeb"
  canvas-slate: "#f8fafc"
  surface-white: "#ffffff"
  surface-muted: "#f1f5f9"
  border-slate: "#e2e8f0"
  ink-primary: "#1e293b"
  ink-strong: "#0f172a"
  ink-secondary: "#475569"
  ink-muted: "#64748b"
  qr-teal: "#0f766e"
typography:
  display:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1.6875rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  title:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "normal"
  body:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "normal"
  label:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.04em"
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  sheet: "20px"
  full: "9999px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.civic-blue}"
    textColor: "{colors.surface-white}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
  button-primary-hover:
    backgroundColor: "{colors.civic-blue-deep}"
  button-secondary:
    backgroundColor: "{colors.surface-white}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "6px 12px"
  button-danger:
    backgroundColor: "{colors.arrears-rose}"
    textColor: "{colors.surface-white}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "8px 14px"
  input-field:
    backgroundColor: "{colors.surface-white}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
  card-surface:
    backgroundColor: "{colors.surface-white}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.lg}"
    padding: "16px"
  chip-status:
    backgroundColor: "{colors.realization-emerald-tint}"
    textColor: "{colors.realization-emerald}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  nav-item-active:
    backgroundColor: "{colors.civic-blue}"
    textColor: "{colors.surface-white}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
  nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
---

# Design System: SIP-PBB Desa

## Overview

**Creative North Star: "Buku Besar Digital Desa"**

Antarmuka SIP-PBB Desa dirancang sebagai **Buku Besar Digital Desa** — ruang kerja operasional harian yang jernih, padat, dan bebas distraksi agar perangkat desa dapat membaca angka ketetapan pajak, melacak status pelunasan per kolektor/wilayah, dan menerbitkan tagihan resmi dengan cepat. Alih-alih tampilan dekoratif, kepadatan informasi ditata melalui kartu putih berbingkai tipis di atas kanvas abu-abu kebiruan terang, sehingga data tabular dan ringkasan KPI langsung menjadi pusat perhatian.

Aplikasi ini dijalankan baik di komputer kantor desa (desktop) maupun langsung di lapangan oleh kolektor atau kepala dusun (ponsel), serta mendukung dua konteks visual khusus yang terpisah dari kanvas kerja utama: tampilan verifikasi QR publik dan lembaran cetak PDF/SPPT resmi. Gerak dan transisi dijaga tetap fungsional dan cepat, serta mematuhi preferensi `prefers-reduced-motion` dengan menonaktifkan animasi berulang dan gerak spasial sembari mempertahankan umpan balik perubahan state (`120ms`).

**Key Characteristics:**
- Kanvas kerja terang dan tenang dengan kartu putih berbingkai tipis serta bayangan ambient ringan.
- Hirarki tipografi padat untuk data numerik Rupiah, NOP, dan tabel multi-kolom.
- Warna aksen biru layanan tunggal sebagai penuntun aksi utama, dipasangkan dengan warna semantik status yang konsisten.
- Adaptasi responsif tegas: sidebar lengket di desktop, bilah navigasi kaca melayang di ponsel, dan modal berubah menjadi *bottom-sheet* di layar sempit.
- Pengecualian konteks khusus yang terdokumentasi untuk halaman verifikasi QR publik dan tata letak cetak resmi.

## Colors

Palet memadukan kanvas netral Slate yang tenang dengan satu aksen Biru Layanan untuk kontrol utama dan tiga warna semantik tegas untuk membedakan realisasi, tunggakan, dan peringatan operasional.

### Primary
- **Biru Layanan** (`civic-blue`): Digunakan pada tombol aksi utama, item navigasi aktif, batang progres capaian desa, tautan aksi QRIS, dan ring fokus aksesibilitas.
- **Biru Layanan Dalam** (`civic-blue-deep`): Digunakan pada kondisi hover tombol utama agar umpan balik interaksi terasa tegas.
- **Biru Layanan Halus** (`civic-blue-tint`): Digunakan sebagai latar belakang item navigasi aktif pada mobile bar, ikon KPI capaian, serta sorotan lembut.

### Secondary
- **Zamrud Realisasi** (`realization-emerald` / `realization-emerald-soft` / `realization-emerald-tint`): Digunakan untuk KPI Realisasi Setoran, badge status `LUNAS`, aksi WhatsApp/pencairan sukses, seri realisasi pada grafik, dan toast sukses.

### Tertiary
- **Mawar Piutang** (`arrears-rose` / `arrears-rose-tint`): Digunakan untuk KPI Sisa Piutang, estimasi denda, badge status `BELUM`, tombol hapus/reset destruktif, dan toast galat.
- **Kuning Peringatan** (`warning-amber` / `warning-amber-tint`): Digunakan untuk badge status data aktif, indikator perhatian, dan status transisi.
- **Teal Verifikasi QR** (`qr-teal`): Pengecualian resmi khusus tampilan verifikasi QR publik (`#qr-verification-view`) agar dokumen verifikasi publik terasa otoritatif dan langsung dibedakan dari meja kerja internal.

### Neutral
- **Kanvas Kertas Dingin** (`canvas-slate`): Latar belakang halaman kerja utama agar kartu putih terpisah tanpa kontras berlebih.
- **Permukaan Putih** (`surface-white`): Latar belakang kartu KPI, panel tabel, modal, dan bilah navigasi desktop.
- **Permukaan Sekunder** (`surface-muted`): Latar belakang header tabel, kotak informasi offline, scrollbar track, dan tombol netral.
- **Garis Bingkai Tipis** (`border-slate`): Pembatas utama kartu, kolom tabel, input, dan divider antarbaris.
- **Tinta Utama & Sekunder** (`ink-strong`, `ink-primary`, `ink-secondary`, `ink-muted`): Hirarki keterbacaan mulai dari angka KPI, isi tabel, label navigasi, hingga metadata deskriptif.

### Named Rules
**The One Primary Accent Rule.** Biru Layanan hanya dipakai untuk aksi utama, status navigasi aktif, dan fokus keyboard; status data wajib memakai semantik Zamrud, Mawar, atau Kuning agar tidak bertabrakan makna.
**The Special Context Isolation Rule.** Warna Teal Verifikasi QR dan kanvas cetak putih polos hanya berlaku di halaman verifikasi QR publik dan area `#print-area`, tidak pernah bocor ke UI kerja utama.

## Typography

**Display Font:** Inter (dengan fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`)
**Body Font:** Inter (dengan fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`)
**Label/Mono Font:** Monospace sistem (`font-mono`) untuk kode NOP dan angka kode dokumen; Inter untuk label UI.

**Character:** Padat, presisi, dan mudah dipindai pada layar kecil maupun tabel penuh angka Rupiah. Penggunaan bobot semi-bold hingga bold mengkompensasi ukuran teks kerja yang ringkas (`11px`–`14px`).

### Hierarchy
- **Display** (`700`, `1.6875rem`, `line-height: 1.2`, `letter-spacing: -0.02em`): Judul utama halaman Verifikasi Dokumen QR publik.
- **Headline** (`700`, `1.25rem`, `line-height: 1.2`, `letter-spacing: -0.015em`): Angka nominal KPI utama pada kartu ringkasan Dashboard.
- **Title** (`700`, `1rem`, `line-height: 1.25`): Judul aplikasi di header (`SIP-PBB Desa`), judul modal, dan judul sub-bagian utama.
- **Body** (`400`, `1rem` dasar / `0.75rem`–`0.875rem` pada kontrol kerja, `line-height: 1.55`): Teks deskriptif, isi modal, dan sel tabel operasional.
- **Label** (`600`, `0.6875rem`–`0.8125rem`, `line-height: 1.2`, `letter-spacing: 0.04em` untuk judul kolom/KPI uppercase): Label form, judul kartu KPI, header tabel, dan tombol aksi.

### Named Rules
**The Tabular Scan Rule.** Seluruh kode NOP ditampilkan dengan gaya monospace dan angka nominal Rupiah diberi bobot `600`–`700` dengan `tracking-tight` agar kolom angka sejajar secara visual saat dipindai.

## Layout

Tata letak menggunakan wadah terpusat maksimal `1280px` (`max-w-7xl`) dengan padding horizontal adaptif (`16px` di mobile, `24px` di tablet, `32px` di desktop) dan header atas lengket (`sticky top-0`) berlatar putih semi-transparan dengan efek kabur (`backdrop-blur-md`). Di layar desktop (`>= 1024px`), ruang dibagi menjadi kisi 12 kolom (`gap: 24px`): 3 kolom kiri untuk sidebar navigasi lengket (`top: 96px`) dan kartu status Mode Offline, serta 9 kolom kanan untuk konten tab aktif.

Di bawah `1024px`, sidebar disembunyikan dan digantikan bilah navigasi bawah melayang (*floating bottom bar*) berjarak `8px` dari tepi layar dengan tinggi minimal `67.2px`, dilengkapi menu popover 2 kolom (`More`) untuk tab sekunder, serta memberi ruang aman `padding-bottom: 88px` pada `body`. Kepadatan jarak menggunakan ritme `8px`, `12px`, `16px`, `20px`, dan `24px`; tabel memakai pembungkus `overflow-x-auto` dan di bawah `640px` beralih ke `table-layout: fixed` dengan `overflow-wrap: anywhere` agar tidak memutus tata letak.

## Elevation & Depth

Sistem kedalaman menggunakan pendekatan **border-first hybrid**: kartu di atas kanvas kerja mengandalkan garis tepi tipis `1px solid #e2e8f0` (sering dengan opasitas `80%`) yang dipadukan bayangan ambient sangat ringan (`shadow-sm`), sementara elemen mengambang seperti modal, popover menu mobile, bilah aksi massal melayang, dan toast memakai bayangan tinggi (`shadow-xl`/`shadow-2xl`) serta lapisan backdrop gelap.

### Shadow Vocabulary
- **Resting Card (`shadow-sm`)** (`box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05)`): Kartu KPI, panel tabel, kotak pencarian, dan tombol nav aktif.
- **Floating Control (`floating-bar`)** (`box-shadow: 0 10px 28px rgba(15, 23, 42, 0.16)`): Bilah navigasi bawah mobile dan popover menu `More`.
- **Modal & Overlay (`shadow-2xl`)** (`box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.25)`): Dialog konfirmasi, modal edit/pembayaran, dan bilah ringkasan aksi batch melayang.
- **Focus Halo (`focus-visible`)** (`outline: 3px solid #2563eb; outline-offset: 2px; box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.18)`): Sorotan aksesibilitas keyboard pada seluruh tombol, tautan, input, dan select.

### Named Rules
**The Border-First Ledger Rule.** Permukaan diam selalu dibatasi garis slate tipis (`1px`) sebelum diberi bayangan; bayangan besar hanya boleh dipakai untuk lapisan yang benar-benar melayang di atas konten.

## Shapes

Bahasa bentuk didominasi sudut membulat lembut yang konsisten agar antarmuka padat tetap terasa ramah: kontainer kartu utama dan modal memakai radius besar (`16px`), kontrol interaktif seperti tombol, input, select, dan item navigasi memakai radius sedang (`12px`), komponen mini atau chip status memakai radius kecil (`8px`), sementara badge indikator, progress bar, dan titik status memakai kapsul penuh (`9999px`). Pada layar sempit (`< 640px`), panel modal menyesuaikan diri menjadi *bottom-sheet* dengan radius `20px` dan margin `12px` dari tepi layar.

## Components

Komponen didesain padat, langsung terbaca, dan responsif terhadap sentuhan maupun navigasi keyboard.

### Buttons
- **Shape:** Sudut membulat sedang (`12px`, atau `8px` untuk tombol ikon/baris tabel ringkas).
- **Primary:** Latar Biru Layanan dengan teks putih, padding kompak (`10px 14px` pada nav/aksi penuh atau `8px 14px` pada tombol dialog), font semi-bold `12px`.
- **Hover / Focus:** Berubah ke Biru Layanan Dalam pada hover; penekanan tombol nav memberi `scale(0.98)` (dinonaktifkan pada `prefers-reduced-motion: reduce`); fokus keyboard memunculkan outline biru `3px` plus halo.
- **Secondary / Danger:** Tombol sekunder berlatar putih dengan garis border slate tipis (`#e2e8f0`) dan teks abu-abu gelap (`#475569`); tombol destruktif atau piutang memakai Mawar Piutang (`#e11d48`) atau varian tint lembut (`#fff1f2` dengan teks `#be123c`).

### Chips
- **Style:** Latar lembut semantik (`#ecfdf5` untuk `LUNAS`, `#fff1f2` untuk `BELUM`, `#fffbeb` untuk badge aktif/peringatan) dengan teks kontras tinggi (`#059669`, `#e11d48`, `#b45309`), radius kecil (`8px`) atau `12px` untuk badge header.
- **State:** Non-interaktif untuk status baris tabel; beranimasi titik nadi (`animate-pulse`) pada badge header saat motion diizinkan, dan statis saat `prefers-reduced-motion: reduce`.

### Cards / Containers
- **Corner Style:** Sudut besar (`16px`, atau `22px` khusus kartu verifikasi QR publik).
- **Background:** Putih bersih (`#ffffff`), dengan pengecualian kartu Status Jatuh Tempo yang memakai gradien gelap (`#0f172a` ke `#1e293b`) untuk kontras penekanan tenggat waktu.
- **Shadow Strategy:** Bingkai `1px solid rgba(226, 232, 240, 0.8)` dengan `shadow-sm`.
- **Internal Padding:** `16px` untuk kartu KPI padat, `20px` untuk panel grafik dan modul kerja.

### Inputs / Fields
- **Style:** Latar putih (`#ffffff`), garis tepi `1px solid #e2e8f0`, radius `12px`, padding `8px 12px` hingga `10px 14px`, ukuran teks `12px`.
- **Focus:** Garis tepi bergeser ke biru `#3b82f6` disertai ring lembut dan outline `focus-visible` biru `3px` untuk navigasi keyboard.
- **Error / Disabled:** Validasi dan umpan balik kesalahan disampaikan melalui teks bantuan semantik Mawar dan notifikasi toast galat.

### Navigation
- **Style, typography, default/hover/active states, mobile treatment:** Di desktop (`>= 1024px`), menu vertikal di dalam kartu putih lengket dengan item radius `12px`, teks `12px`, ikon tetap lebar `16px`; state default berwarna `#475569` dengan hover latar `#f1f5f9`, sedangkan state aktif memakai latar penuh `#2563eb` dan teks putih. Di mobile (`< 1024px`), beralih ke bilah kaca melayang di bawah (`rgba(255,255,255,0.96)` + `backdrop-filter: blur(12px)`) berisi 4 tab utama plus tombol `More` yang membuka grid menu 2 kolom.

### Signature Components
- **Bilah Aksi Batch Melayang (`#batch-summary-bar`):** Bilah melayang gelap/kontras di bagian bawah layar ketika item dipilih untuk aksi massal; masuk dan keluar dengan animasi fade+slide (`tabFadeIn`/`tabFadeOut` saat `prefers-reduced-motion: reduce`), dan otomatis melebar penuh di layar `< 640px`.
- **Toast Notifikasi (`#toast-container`):** Umpan balik mengambang di pojok kanan bawah berlatar gelap semantik (`bg-emerald-900` untuk sukses, `bg-rose-900` untuk galat), radius `16px`, tampil `2.5 detik` dengan transisi opacity/posisi.
- **Kartu Verifikasi QR Publik (`#qr-verification-view`) & Area Cetak (`#print-area`):** Konteks khusus yang diisolasi oleh kelas `body.qr-verification` dan `@media print` sehingga dokumen publik maupun cetak surat resmi tampil bersih sesuai peruntukannya.

## Do's and Don'ts

### Do:
- **Do** pertahankan latar `#f8fafc` dan kartu `#ffffff` berbingkai `1px solid #e2e8f0` agar hierarki angka buku besar tetap jernih.
- **Do** gunakan warna semantik secara disiplin: Biru Layanan untuk aksi/navigasi, Zamrud untuk realisasi/lunas, Mawar untuk tunggakan/hapus, dan Kuning untuk status perhatian.
- **Do** pastikan setiap kontrol interaktif mempertahankan indikator `:focus-visible` `3px solid #2563eb` dan transisi non-spasial singkat (`120ms`) saat `prefers-reduced-motion: reduce`.
- **Do** jaga agar modal responsif menjadi *bottom-sheet* di bawah `640px` dan tabel terbungkus `overflow-x-auto`.

### Don't:
- **Don't** campurkan tema Teal Verifikasi QR (`#075e54`–`#15947f`) atau gaya cetak polos ke dalam tab operasional utama aplikasi.
- **Don't** gunakan bayangan berat (`shadow-xl`/`shadow-2xl`) pada kartu statis di halaman; simpan hanya untuk modal, toast, popover, dan bilah aksi melayang.
- **Don't** hilangkan umpan balik perubahan state atau ubah animasi `tabFadeIn`/`tabFadeOut` tanpa menjaga event transisi komponen melayang saat `prefers-reduced-motion: reduce`.
