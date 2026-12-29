# heilnos — Frame Studio

Aplikasi web **single-file HTML** (`index.html`) yang menggabungkan dua studio portofolio dalam satu antarmuka terpadu tanpa reload:

1. **IG Duet Studio** — Generator frame portofolio Instagram dua foto (atas–bawah)
2. **Dusk Frame Studio** — Template bingkai EXIF klasik bergaya analog/galeri untuk Threads & Instagram

## Fitur Utama

### IG Duet Studio
- Upload 2 foto (Atas & Bawah) dengan klik atau *drag-and-drop*, tombol **Tukar**, dan pengatur posisi vertikal (slider atau geser langsung di pratinjau).
- Caption subtitle di dalam foto dengan tanda kutip otomatis (opsional) dan pengatur gelap bawah (*vignette*).
- Pilihan font kanvas **Montserrat** & **Poppins**, toggle **Bold** / **Italic**, dan slider ukuran teks.
- Watermark & tanggal portofolio (`Overlay Atas`, `Footer Bar`, atau `Sembunyikan`).
- Format rasio IG **4:5** (`2160 × 2700 px`) & **3:4** (`2160 × 2880 px`), ekspor langsung ke **PNG**.

### Dusk Frame Studio
- 3 gaya bingkai klasik: **Gallery White**, **Dark Film**, dan **Warm Analog**.
- 3 pilihan rasio: **4:5**, **ASLI**, dan **1:1**.
- **Posisi Foto dalam Bingkai**: slider **Horizontal**, **Vertikal**, **Zoom Foto (`100%–200%`)**, tombol **Tengah**, serta geser langsung foto di pratinjau.
- Pembaca metadata **EXIF JPEG otomatis** (Kamera, Focal Length, Aperture, Shutter Speed, ISO, Tanggal).
- Toggle **Date Stamp Klasik** oranye ala kamera film & slider ketebalan bingkai.
- Penyusun **Caption Threads Siap Post** dengan tombol salin sekali klik.
- Modal ekspor dengan opsi **Download PNG**, **Download JPG**, **Salin Gambar**, dan **Share**.

### Pengalaman Terpadu
- Navigasi tab di atas berpindah tanpa reload; seluruh foto dan isian di tiap tab tetap tersimpan saat berpindah.
- Layout responsif **kiri–kanan** di laptop & tablet, serta pratinjau di atas dan kontrol ramah sentuhan di HP.
- Dukungan `@media print` yang hanya mencetak kanvas dari tab yang sedang aktif.

## Cara Pakai & GitHub Pages
- Buka langsung file `index.html` di browser, atau aktifkan **Settings → Pages → Deploy from a branch (`main`, `/ (root)`)**.
- Semua proses pengeditan dan ekspor gambar berjalan **100% lokal di browser** perangkatmu tanpa mengirim foto ke server mana pun.
