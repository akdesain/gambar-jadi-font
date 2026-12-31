# Changelog

Semua perubahan penting Gambar Jadi Font dicatat di file ini.
Format mengikuti Keep a Changelog dan penomoran versi semantik.

## [1.0.0] - 2026-12-31

### Ditambahkan

- Ligature Pro (GSUB dlig) 20 pasangan dengan lembar template
  khusus, preset baris gambar bebas, komposisi otomatis, dan toggle
  preview/export.
- Mode upload gambar bebas (tanpa kotak) dengan preset urutan
  7 baris + ligature / 6 baris contoh lama / kustom, QC per glyph
  per posisi, dan pilihan mode eksplisit vs template berkotak.
- Paket rilis GitHub siap push: index.html mandiri satu file,
  README bahasa Indonesia, LICENSE proprietary, .gitignore,
  CHANGELOG, dan workflow GitHub Pages.
- Mode MyFonts: set Latin lengkap 187 glyph terlihat, template
  3 lembar, aksen composite, dan paket submit ZIP.
- Kerning otomatis dari profil bentuk glyph (ringan/sedang/kuat).
- Export OTF, TTF, WOFF, dan WOFF2 dengan validasi struktural
  ketat per format di panel QC.
- Template outline contoh tipis ukuran asli dan toleransi glyph
  keluar kotak selama tidak menyentuh glyph tetangga.
- Mode GraphicRiver/minimal: Basic Latin 95 + ligature 7,
  template cetak 2 lembar, specimen PNG.
