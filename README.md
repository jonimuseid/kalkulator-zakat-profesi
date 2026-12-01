# Kalkulator Zakat Profesi — Kreator Konten

Entri Code for Change (Devpost, tenggat 2 Des 2026 08:00 WIB). Aplikasi web statis,
satu file, tanpa dependensi eksternal — bekerja offline dari `file://`.

## Membuka

Buka `index.html` di browser apa pun (klik ganda, atau seret ke jendela browser).
Tidak butuh server, tidak butuh internet. Contoh naskah dimuat otomatis saat halaman
dibuka; tombol **Muat contoh naskah** mengembalikannya, **Nolkan semua** mengosongkan
tabel.

## Isi

Kalkulator interaktif zakat profesi bagi kreator konten berpenghasilan fluktuatif
multi-sumber (AdSense, Endorse, Gift live, Afiliasi), berdasarkan naskah artikel
Ahmad Jamaluddin Faseh, "Model Perhitungan dan Waktu Pembayaran Zakat Profesi bagi
Content Creator Berpenghasilan Fluktuatif Multi-Sumber" (Rev2, 10 November 2026).

- Nisab editable (default Rp91.681.728/tahun, SK Ketua BAZNAS No. 15/2026, 85 gram
  emas); ambang bulanan 1/12 = Rp7.640.144.
- Toggle kadar: 2,57% (tahun Masehi, default) / 2,5% (tahun Hijriah).
- Tabel 12 bulan × 4 sumber, total bulanan dan akumulasi berjalan Model C live.
- Empat model: A' (ambang bulanan 1/12), B (total setahun), C (akumulasi berjalan,
  rekomendasi naskah, lengkap dengan jadwal pembayaran), B' (saldo akhir tahun,
  pembanding saja — diberi label jelas, dengan input saldo akhir tahun).
- Perbandingan batang keempat hasil, penjelasan tiap model, aturan *milk tamm*
  untuk gift/afiliasi, disclaimer, dan daftar sumber (fatwa, UU 23/2011, PMA 31/2019,
  SK BAZNAS 15/2026, naskah).

## Desain

Mengikuti skill `frontend-design` (two-pass: rencana dulu, baru build). Arah visual:
buku besar/ledger — kertas hangat, hijau zamrud pekat, garis emas; judul serif
(Georgia), isi sans sistem; tabel kalkulator sebagai hero. Tanpa label all-caps,
tanpa satu kata aksen, tanpa kartu identik, tanpa "→" di tombol.

## Verifikasi (diukur langsung di halaman, 1 Des 2026)

Dengan contoh naskah dimuat, kadar Masehi 2,57% — **keempat target cocok persis**:

| Model | Terukur | Target naskah |
|---|---|---|
| A' | Rp11.642.100 | Rp11.642.100 |
| B | Rp11.642.100 | Rp11.642.100 |
| C | Rp10.768.300 (Maret Rp3.289.600; Juli Rp3.752.200; November Rp3.726.500), sisa Rp34.000.000 dibawa ke tahun berikut | sama |
| B' (saldo Rp100.000.000) | Rp2.570.000 | Rp2.570.000 |

Total setahun contoh: Rp453.000.000. Ambang bulanan: Rp7.640.144.

Tes tambahan yang dijalankan (Playwright headless, Chromium): toggle Hijriah
menghasilkan B = Rp11.325.000 (453 jt × 2,5%) dan C = Rp10.475.000; tombol
Nolkan semua mengnolkan A'/B/C (B' tetap mengikuti input saldo); Muat contoh
naskah mengembalikan angka; edit satu sel memperbarui total secara live; tidak ada
error JavaScript; **nol permintaan jaringan** (hanya file itu sendiri).

Screenshot terverifikasi (dibaca langsung, bukan sekadar diambil):

- `../shots/desktop-1920.png` (1920×1080) dan `../shots/desktop-full.png`
- `../shots/mobile-390.png` (390×844) dan `../shots/mobile-full.png`

Dua cacat ditemukan saat peninjauan screenshot dan sudah diperbaiki: (1) kolom
akumulasi tabel terpotong di desktop — chip "bayar" kini di baris sendiri;
(2) halaman meluber horizontal di lebar 390px (scrollWidth 546) karena
`white-space:nowrap` pada `.amount` menurun ke catatan kecil di dalamnya dan
menggelembungkan grid — diperbaiki, scrollWidth kini 390 persis.

## Batas yang jujur

- Tabel di layar kecil (≤390px) bergeser horizontal di dalam wadahnya — disengaja
  (12 bulan × 4 sumber tidak muat tanpa mengecilkan input sampai tak terbaca);
  seluruh bagian lain halaman muat penuh tanpa geser.
- Perhitungan memakai penghasilan bersih yang diinput pengguna; aplikasi tidak
  memverifikasi apakah suatu penghasilan sudah bersih atau belum.
- Model B' sengaja diberi label pembanding karena tidak berdasar pada kedua fatwa.
