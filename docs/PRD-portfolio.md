# PRD – Web Portfolio Pribadi

Versi 1.4 · Desember 2026 · Status: selesai, siap dipublikasikan

**Perubahan v1.4:** kartu kerja sama dan panel kontak didesain ulang. Kartu page 3 kini memakai foto penuh (edge to edge) dengan scrim gradasi gelap, nomor urut berbentuk pil, dan nama mitra serif di kiri bawah. Panel kontak memakai latar gradasi hijau tua, status ketersediaan, pasangan tombol WhatsApp + salin email di tengah, marquee logo dengan tepi memudar, dan footer dua kolom. Foto profil di hero diberi gradasi bawah agar menyatu dengan latar, ditambah glow sage lembut di belakangnya.

**Perubahan v1.3:** slideshow hero diperbaiki agar keempat foto selalu tampil saat bergeser; logo sosial mengambang terus setelah muncul; foto hero dan profil memakai aset resolusi penuh beserta versi `.webp`; panel kontak memakai panggung sage muda, judul dua warna, dan tombol CTA sage agar lebih dekat dengan referensi.

**Perubahan v1.2:** panel Kontak (page 4) didesain ulang mengikuti referensi panel gelap: kolom navigasi di kiri, kolom tautan sosial di kanan, judul dan tombol salin email di tengah, logo mitra berjalan, serta satu tombol WhatsApp di tengah bawah. Kartu kontak pada v1.1 dihapus.

**Perubahan v1.1:** bagian Kontak (page 4) kembali memakai **kartu kontak**. Daftar teks "IKUTI DI" diganti 5 kartu (lihat 5.4).

---

## 1. Ringkasan

Web portfolio satu halaman panjang (4 section) untuk keperluan kerja. Dipakai untuk memperkenalkan diri, menampilkan insight, menampilkan kerja sama dengan mitra, dan memudahkan orang menghubungi pemilik portfolio.

Inspirasi: situs Lando Norris (foto di tengah, teks besar di belakang, kartu dengan potongan foto, panel kontak).

**Tujuan utama**
1. Kesan pertama kuat dan profesional di halaman utama.
2. Pengunjung langsung paham siapa pemiliknya, berbasis di mana, dan cara menghubunginya.
3. Nyaman dilihat: tenang, rapi, tidak membuat pusing.

**Bukan tujuan (tahap ini)**: blog, CMS, login, multi-bahasa, backend.

## 2. Pengguna

| Pengguna | Kebutuhan |
|---|---|
| Calon klien atau perekrut | Melihat profil dan hasil kerja dengan cepat, lalu menghubungi lewat WhatsApp |
| Calon mitra atau brand | Melihat daftar kerja sama sebelumnya |
| Pengunjung dari sosmed | Mengikuti akun TikTok, Instagram, Threads |

Perangkat utama: HP (mayoritas dari sosmed) dan laptop.

## 3. Prinsip desain

- **Dua warna dasar: putih dan hijau.** Hijau boleh dipakai sebagai gradasi halus (hero, page 3, panel kontak) untuk memberi kedalaman; warna tetap tenang dan tidak mencolok.
- **Dua font:** Space Grotesk untuk teks UI dan Instrument Serif untuk nama besar di hero serta nama mitra di kartu projek. Hierarki tetap dibuat lewat ukuran dan ketebalan.
- **Efek tenang.** Gerakan pendek, lambat, tanpa blur berlebihan, tanpa garis dekoratif yang mengganggu. Mengikuti pengaturan "kurangi gerakan" milik perangkat.
- **Kartu adalah bahasa visual utama:** kartu BASE dan kartu foto potongan; panel kontak memakai kolom tautan (lihat bagian 5).

### Token desain

| Nama | Nilai | Dipakai untuk |
|---|---|---|
| Putih | `#FFFFFF` | Latar page 2, teks di atas hijau |
| Hijau hutan | `#1D3A2C` | Latar page 3 (gradasi `#21402F` → `#162C21`) |
| Hijau tua | `#0D1310` | Panel kontak dan scrim kartu foto |
| Sage | `#D8E7BD` | Baris kedua judul kontak, tombol CTA, nomor kartu |
| Sage muda | `#E9EFDF` | Panggung page 4 di sekeliling panel |
| Kertas | `#F3F3EF` | Kartu BASE |
| Teks gelap | `#111111` | Teks di atas putih |
| Font | Space Grotesk, Instrument Serif | UI dan nama besar |
| Radius | 14 sampai 16 px (kartu kecil), 26 px (kartu foto), 30 px (panel) | |

## 4. Struktur halaman

### Page 1 – Halaman utama (hero)

- Latar: **4 foto alam** berganti otomatis tiap 5,5 detik dengan slide horizontal, titik penanda di bawah (di HP titik ada di atas).
- Teks nama besar di tengah, di belakang foto.
- Foto diri di tengah bawah, PNG tanpa background, menimpa teks nama. Tepi bawah foto memudar lewat mask gradasi agar menyatu dengan latar, dengan glow sage tipis di belakangnya.
- 3 logo mengambang (TikTok, Instagram, Threads) di belakang foto.
  - Saat halaman dibuka, logo **keluar dari belakang foto** satu per satu, lalu terus mengambang naik-turun pelan.
  - Laptop: nama akun muncul otomatis saat kursor diarahkan (hover).
  - HP: nama akun muncul saat logo disentuh, sentuh lagi untuk menutup.
- Pojok kiri bawah: **kartu BASE** (lihat bagian 5.1).
- Saat discroll, page 1 diam di tempat dan redup tipis, page 2 naik menutupinya.

### Page 2 – Insight

- Judul besar "INSIGHT".
- **3 foto melayang** berbingkai putih seperti foto cetak, ukuran dan posisi berbeda, masing-masing dengan judul kecil di bawahnya.
- Latar putih. Foto muncul dengan fade lembut saat pertama terlihat.
- HP: foto tersusun ke bawah, selang-seling kiri dan kanan.

### Page 3 – Projek kerjasama

- Latar hijau hutan bergradasi halus, judul putih, garis pemisah judul memudar ke kanan.
- **3 kartu foto penuh** (lihat 5.2): foto mengisi seluruh kartu, scrim gradasi gelap di bawah, nomor urut pil di kiri atas, nama mitra serif dan label jenis kerja sama di kiri bawah.
- Transisi dari page 2: perubahan warna putih ke hijau, isi muncul pelan.

### Page 4 – Kontak

- Lembaran sage muda bersudut atas membulat naik menutupi page 3. Tepi atas lembaran memakai gradasi hijau tua ke sage agar menyatu dengan page 3.
- **Panel hijau tua bergradasi** dengan sudut membulat berisi:
  - Kiri atas: label **Halaman** dan daftar Beranda, Insight, Projek, Kontak.
  - Tengah: judul dua warna "MARI / BEKERJA SAMA.", satu paragraf pendek, status ketersediaan, lalu tombol **Hubungi via WhatsApp** dan tombol salin email berdampingan.
  - Kanan atas: label **Terhubung** dan tautan WhatsApp, Instagram, TikTok, Threads.
  - Bawah: barisan logo mitra berjalan pelan dengan tepi memudar, lalu footer catatan kiri/kanan.
- Tidak ada foto dan tanda tangan di panel.
- Email disalin lewat tombol pil di tengah panel, bukan lagi kartu Email.

## 5. Spesifikasi kartu (desain kartu dipertahankan)

### 5.1 Kartu BASE (page 1, kiri bawah)
Mengikuti referensi kartu "BASE / TABALONG".
- Label kecil **BASE** di atas kartu.
- Kartu warna kertas `#F3F3EF`, border tipis 1 px, radius 16 px, lebar 164 px, teks tengah.
- Isi dari atas ke bawah: **logo Banjarmasin (`BJM`)**, teks **BANJARMASIN**, garis pembatas tipis, ikon WhatsApp, teks "CHAT WHATSAPP / HUBUNGI SAYA".
- Bagian WhatsApp bisa diklik (`wa.me/<nomor>`), ikon berubah hijau saat disorot.

### 5.2 Kartu foto potongan (page 3, mengikuti kartu Lando Norris)
- Rasio sekitar 1 : 1,03, radius 24 px, border putih 1,5 px, latar hijau tua.
- Foto mengisi bagian atas dengan tepi bawah **terpotong miring** (ada takikan di kanan).
- Bawah kartu: judul di kiri, label (jenis kerja sama + tahun) di kanan.
- Saat disorot: foto zoom sangat kecil. Tidak ada kilau atau kemiringan.

### 5.3 Foto melayang (page 2)
- Bingkai putih tebal 8 px, radius 20 px, bayangan lembut.
- Lebar sekitar 26%, 24%, dan 25% dari area. Kemiringan kecil berbeda tiap foto.
- Judul kecil (huruf kapital, 0,72 rem) di bawah foto.

### 5.4 Panel kontak (page 4)
Mengikuti referensi panel gelap: judul besar di tengah, kolom tautan di kiri dan kanan, logo mitra di bawah.
- Panel penuh dengan latar `#0D1310` di atas panggung sage muda `#E9EFDF`, radius 30 px, padding 28 sampai 64 px.
- **Kolom kiri:** label kecil `HALAMAN` dan empat tautan navigasi.
- **Kolom tengah:** eyebrow "03 — Kontak", judul dua baris "MARI / BEKERJA SAMA." (baris pertama putih, baris kedua sage), paragraf pengantar, dan tombol email bergaris bawah.
- **Kolom kanan:** label kecil `TERHUBUNG` dan tautan WhatsApp, Instagram, TikTok, Threads, rata kanan di desktop.
- Tautan memakai huruf kapital kecil dengan garis bawah animasi saat disorot atau difokus keyboard.
- Tombol email menyalin alamat ke clipboard; teks berubah menjadi "TERSALIN" selama 1,6 detik, lalu kembali.
- Baris bawah: marquee logo mitra (garis tipis atas dan bawah), lalu catatan kiri, tombol WhatsApp berbentuk pil sage di tengah, dan catatan kanan.
- Di layar sempit susunan menjadi satu kolom: judul, email, dua kolom tautan, marquee, tombol, catatan.

## 6. Efek dan transisi

| Perpindahan | Efek | Catatan |
|---|---|---|
| Page 1 ke 2 | Page 1 diam, page 2 naik menutupi, page 1 redup maksimal 40% | Sudut atas page 2 membulat |
| Page 2 ke 3 | Latar berubah putih ke hijau, isi page 3 fade pelan | Tanpa gradasi |
| Page 3 ke 4 | Lembaran sage muda bersudut membulat naik menutupi hijau | Bayangan sangat tipis |

Aturan umum: durasi 0,6 sampai 1 detik, geser maksimal 16 px, tanpa blur, tanpa parallax. Semua efek dimatikan bila perangkat meminta "kurangi gerakan".

## 7. Aset foto dan struktur folder

Seluruh foto dimasukkan ke folder `assets/images/` sesuai tabel. **Nama file harus persis sama** agar kode bisa langsung membacanya.

```
portfolio/
├── index.html
├── docs/
│   └── PRD-portfolio.md
└── assets/
    └── images/
        ├── logo/
        │   └── BJM.png
        ├── hero/
        │   ├── alam1.jpg + alam1.webp
        │   ├── alam2.jpg + alam2.webp
        │   ├── alam3.jpg + alam3.webp
        │   └── alam4.jpg + alam4.webp
        ├── profile/
        │   ├── saya.png
        │   └── saya.webp
        ├── insight/
        │   ├── insight1.jpg
        │   ├── insight2.jpg
        │   └── insight3.jpg
        ├── kerjasama/
        │   ├── kerjasama1.jpg
        │   ├── kerjasama2.jpg
        │   └── kerjasama3.jpg
        ├── mitra/
        │   ├── mitra1.svg  …  mitra6.svg
        └── meta/
            ├── favicon.png
            └── og-image.jpg
```

| File | Dipakai di | Ukuran disarankan | Format | Catatan |
|---|---|---|---|---|
| `BJM` | Kartu BASE, page 1 | 512 × 512 px | PNG atau SVG | Latar transparan |
| `alam1` sampai `alam4` | Latar page 1 | 1920 × 1080 px | JPG atau WebP | Lanskap, di bawah 400 KB per foto, hindari objek penting di tepi |
| `saya` | Foto tengah page 1 | 1200 × 1600 px (3:4) | PNG atau WebP | **Tanpa background**, potongan sampai pinggang, di bawah 500 KB |
| `insight1` | Page 2, foto kiri | 1200 × 1500 px (4:5) | JPG atau WebP | |
| `insight2` | Page 2, foto tengah | 1200 × 1200 px (1:1) | JPG atau WebP | |
| `insight3` | Page 2, foto kanan | 1200 × 1600 px (3:4) | JPG atau WebP | |
| `kerjasama1` sampai `3` | Kartu page 3 | 1200 × 1000 px (6:5) | JPG atau WebP | Bagian bawah foto terpotong miring, jangan taruh teks penting di sana |
| `mitra1` sampai `6` | Barisan logo page 4 | tinggi 128 px | PNG atau SVG | Logo **putih atau satu warna**, latar transparan (tampil di atas hijau) |
| `favicon` | Tab browser | 256 × 256 px | PNG | |
| `og-image` | Pratinjau saat link dibagikan | 1200 × 630 px | JPG | |

Tips: kompres foto lewat tinypng atau squoosh sebelum dimasukkan, agar halaman cepat dibuka di HP.

## 8. Konten yang perlu diisi

| Data | Status |
|---|---|
| Nama lengkap (teks besar di page 1) | Terisi — Muhammad Syafi’e |
| Username TikTok, Instagram, Threads | Terisi — `@mhmddsyfie` |
| Nomor WhatsApp (format 628…) | Terisi — `6285161641199` |
| Email | Terisi — `mhmdsyfie@gmail.com` |
| Judul dan keterangan 3 insight | Terisi — TikTok, Instagram, Threads |
| Nama mitra, jenis kerja sama, tahun (3 projek) | Terisi — Eiger, 3second, Smartfren (2026) |
| Paragraf pengantar page 4 | Terisi |

## 9. Persyaratan teknis

- Satu file `index.html` dengan CSS dan JS di dalamnya (tanpa framework), memuat font dari Google Fonts.
- Responsif: HP 360 px, tablet, laptop, layar lebar.
- Aksesibilitas: kontras teks memadai, fokus keyboard terlihat, `alt` pada semua gambar, `prefers-reduced-motion` dihormati.
- Performa: empat foto hero dimuat `eager` agar slideshow tidak kosong, foto lain `lazy`; total berat halaman target di bawah 3 MB.
- SEO dasar: `<title>`, deskripsi, `og-image`, favicon.
- Tautan sosmed dan WhatsApp dibuka di tab baru.

## 10. Kriteria selesai

1. Semua foto asli terpasang dengan nama sesuai tabel dan tidak ada placeholder tersisa.
2. Nama, username, nomor WhatsApp, dan email sudah benar dan semua tautan diuji.
3. Tidak ada garis, bintik, atau tepi bergerigi yang terlihat saat scroll di HP dan laptop.
4. Tautan kontak berfungsi: WhatsApp dan sosial terbuka di tab baru, tombol email menyalin alamat dan menampilkan "TERSALIN".
5. Tidak ada hentakan atau lompatan di tiga perpindahan page.
6. Halaman terbuka cepat di jaringan HP biasa.

## 11. Tahap berikutnya

1. Ganti foto insight/projek dan wordmark mitra dengan aset asli bila tersedia.
2. Publikasikan ke hosting statis, lalu ganti `og:image` menjadi URL absolut.

## 12. Catatan perubahan dan pertanyaan terbuka

- Foto alam sekarang **4** (`alam1` sampai `alam4`), sebelumnya direncanakan 5. Keempatnya sudah terpasang bersama versi `.webp`.
- Jumlah logo mitra di page 4 (6) bisa dikurangi sesuai jumlah mitra sebenarnya.
- Panel kontak tidak lagi memakai kartu; ikon sosial hanya muncul di hero.
- Perlu keputusan: apakah kartu di page 3 perlu garis putih tipis di tepi potongan foto seperti referensi, atau tetap polos.