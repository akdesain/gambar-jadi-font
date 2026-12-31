# Gambar Jadi Font

Tool web satu file untuk mengubah sheet gambar glyph menjadi font
OTF / TTF / WOFF / WOFF2. Upload satu gambar glyph sheet atau gambar
di template kotak cetak, tool memotong tiap glyph, men-trace outline-nya,
menghitung kerning otomatis dari bentuk glyph, dan merakit font siap unduh.

Semua proses berjalan lokal di browser. Gambar yang diupload tidak
dikirim ke server atau layanan luar mana pun dan tidak disimpan.

## Fitur

- Dua mode upload: **gambar bebas (tanpa kotak)** — satu gambar lembar
  glyph bebas tanpa garis kotak/label, baris dan glyph dideteksi dari
  tinta, urutan karakter bisa dipilih (preset 7 baris + ligature,
  preset 6 baris Basic Latin contoh lama, atau kustom per baris) dan
  dikoreksi sebelum export, dengan QC per glyph: terdeteksi vs target
  per baris, posisi glyph hilang/kelebihan, peringatan glyph menyatu
  atau terpotong — dan **template berkotak** 2-3 lembar.
- Mode GraphicRiver / minimal: Basic Latin 95 karakter + 7 ligature
  (fi, fl, ff, ffi, ffl, st, ct), template cetak 2 lembar.
- Mode MyFonts (Monotype): set Latin lengkap 187 glyph terlihat
  (di atas minimum rekomendasi 186), aksen composite dari 9 komponen,
  mata uang, kutip lengkung, guillemet, template 3 lembar, dan paket
  submit ZIP (1 file font + 5 promo PNG 2000x1000 + deskripsi/tags/harga).
- Glyph keluar kotak sedikit masih bisa diambil utuh selama tidak
  menyentuh glyph tetangga; lembar template tertukar terdeteksi otomatis.
- Template outline contoh tipis ukuran dan posisi asli di tiap kotak,
  pilihan outline / kosong, badge penanda lembar.
- Ligature Pro (GSUB dlig) 20 pasangan: fb fh fj fk ft fy sp si ss sh
  ch th ck gi gy ij ll tt tz qu. Slot manual dari lembar template
  Ligature Pro / preset 9 baris gambar bebas, atau komposisi otomatis
  dari huruf penyusunnya bila slot kosong (QC membedakan manual vs
  otomatis). Toggle dlig mengatur preview dan export.
- Kerning otomatis (ringan / sedang / kuat) dihitung dari profil bentuk
  glyph, ditulis sebagai GPOS kern + tabel kern; GSUB liga untuk ligature.
- Export OTF (CFF + hinting terukur), TTF (glyf quadratic), WOFF, WOFF2,
  semuanya dengan cmap, ligature, kerning, dan metadata yang sama.
- Panel QC otomatis: kelengkapan glyph, ligature, kerning, bounds,
  baseline, outlier, dan validasi struktural ketat tiap format sebelum
  tombol unduh aktif. Format yang gagal QC tidak bisa diunduh.
- Metadata font dari isian pengguna: nama, desainer, foundry, versi,
  trademark, lisensi, dan fsType embedding.
- Tanpa server dan tanpa request eksternal: library font, contoh sheet,
  dan semua template tertanam di dalam index.html.

## Cara jalan lokal

Klik dua kali `index.html` — selesai. Tidak perlu install apa pun dan
tidak perlu koneksi internet.

Bila ingin lewat server lokal (opsional):

    python3 -m http.server 8000

lalu buka alamat localhost port 8000 di browser.

## Cara deploy GitHub Pages

1. Buat repo baru kosong di GitHub (tanpa README / LICENSE bawaan).
2. Upload seluruh isi paket ini ke repo, termasuk folder `.github`,
   atau push dengan git ke branch `main`.
3. Di repo buka Settings, lalu Pages, lalu Build and deployment,
   dan pilih Source: GitHub Actions.
4. Workflow `.github/workflows/pages.yml` men-deploy situs otomatis.
   Push berikutnya ke `main` men-deploy ulang.

## Struktur repo

- `index.html` — tool lengkap satu file (semua aset tertanam).
- `README.md` — dokumen ini.
- `LICENSE` — lisensi proprietary Aan Kurniawan / Akdesain.
- `.gitignore` — file sistem/editor dan hasil export yang tidak perlu
  masuk repo.
- `CHANGELOG.md` — catatan versi rilis.
- `.github/workflows/pages.yml` — workflow deploy GitHub Pages.

## QC rilis 1.0.0

- Contoh gambar bebas 7 baris: 95/95 Basic Latin, ligature 7/7;
  contoh lama 6 baris: 95/95 Basic Latin, ligature kosong terdeteksi.
- Contoh GraphicRiver: 95/95 Basic Latin, ligature 7/7.
- Ligature Pro: 20/20 GSUB dlig terbaca parser eksternal fontTools,
- Mode MyFonts: 187/187 glyph terlihat, mata uang 5/5,
  aksen composite lengkap.
- Export OTF / TTF / WOFF / WOFF2 valid dibaca parser eksternal
  fontTools (tabel, cmap, GSUB liga, GPOS kern utuh).
- Console error 0, request eksternal 0, tidak ada kredensial, email,
  atau data pribadi di dalam paket.
- Semua file teks valid UTF-8 dan workflow YAML valid.

Catatan jujur: QC teknis ini bukan jaminan font diterima marketplace.
Keputusan penerimaan GraphicRiver / MyFonts ada di tim review masing-
masing, dan outline hasil trace raster tetap lebih kasar dari gambar
vector asli. Pastikan glyph yang di-trace adalah karya sendiri.

## Lisensi

Proprietary, lihat `LICENSE`. Library opentype.js 1.3.4 yang tertanam
di `index.html` berlisensi MIT dan tetap tunduk pada lisensinya sendiri;
pemberitahuan MIT-nya tercantum di `LICENSE`.
