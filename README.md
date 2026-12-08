# Kalkulator Hukum Faraday

Kumpulan kalkulator web untuk soal elektrolisis. Tanpa instalasi, cukup buka di browser.

**Demo Faraday I:** https://USERNAMEKAMU.github.io/kalkulator-elektrolisis/
**Demo Faraday II:** https://USERNAMEKAMU.github.io/kalkulator-elektrolisis/faraday2.html

## Isi

- `index.html`: Kalkulator Hukum Faraday I (massa, waktu, dan arus)
- `faraday2.html`: Kalkulator Hukum Faraday II (perbandingan dua sel seri)

## Hukum Faraday I

Massa zat yang dihasilkan sebanding dengan muatan listrik yang dialirkan.

- Q = I × t
- mol elektron = Q ÷ F
- mol zat = mol elektron ÷ n
- m = mol zat × Mr
- F (tetapan Faraday) = 96.500 C/mol

Fitur:

- Tiga mode hitung: massa, waktu, dan arus listrik
- 13 zat bawaan (Cu, Ag, Au, Al, Zn, Ni, Cr, Sn, Pb, Na, H₂, O₂, Cl₂) beserta reaksinya
- Volume gas pada STP (22,4 L/mol) dan RTP (24 L/mol)
- Ilustrasi sel elektrolisis yang ikut berubah mengikuti hasil

## Hukum Faraday II

Pada muatan listrik yang sama, massa zat yang dihasilkan sebanding dengan massa ekuivalennya (Ar ÷ n).

- m₁ : m₂ = (Ar₁ ÷ n₁) : (Ar₂ ÷ n₂)

Fitur:

- Mode **Cari massa B** (Ar dan n kedua zat diketahui)
- Mode **Cari Ar B** (massa kedua zat diketahui)
- 10 zat bawaan, atau isi manual
- Menampilkan massa ekuivalen, perbandingan massa, mol elektron, dan muatan listrik

## Contoh

**Faraday I.** Tembaga (Cu), arus 2 A, waktu 30 menit:

- Q = 2 × 1.800 = 3.600 C
- mol elektron = 3.600 ÷ 96.500 ≈ 0,0373 mol
- mol Cu = 0,0373 ÷ 2 ≈ 0,0187 mol
- massa Cu = 0,0187 × 63,5 ≈ **1,19 gram**

**Faraday II.** Sel perak (Ag) dan tembaga (Cu) disusun seri. Massa Ag yang mengendap 10,8 gram:

- massa ekuivalen Ag = 108 ÷ 1 = 108
- massa ekuivalen Cu = 63,5 ÷ 2 = 31,75
- massa Cu = 10,8 × 31,75 ÷ 108 = **3,175 gram**

## Cara menjalankan

1. Unduh file `index.html` dan `faraday2.html`.
2. Buka dengan browser (Chrome, Firefox, Safari, dll.).

Atau pakai lewat GitHub Pages: **Settings → Pages → Branch: main, folder / (root) → Save**.

## Struktur

    index.html      kalkulator Faraday I
    faraday2.html   kalkulator Faraday II
    README.md       dokumentasi

## Catatan

Hasil dihitung dengan asumsi efisiensi arus 100% dan massa atom relatif yang dibulatkan. Gunakan sebagai alat bantu belajar.

## Lisensi

Bebas dipakai dan dimodifikasi untuk belajar dan mengajar.
