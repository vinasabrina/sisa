# Sisa

Aplikasi pencatat pengeluaran harian untuk anak kos. Catat dalam 30 detik sehari, tahu sisa uang sampai gajian.

**Live:** https://vinasabrina.github.io/sisa/

## Masalah

Anak kos sering kehabisan uang sebelum gajian karena tidak tahu uangnya habis untuk apa.

## Solusi

- **Uang bulanan & tanggal gajian** — atur sekali, Sisa menghitung sisanya.
- **Jatah hari ini** — pengingat berapa yang boleh dipakai per hari sampai gajian berikutnya.
- **Peta Uang** — ke mana setiap rupiah pemasukan dibagi (donat + alur uang + terpakai per kategori).
- **Insight** — ringkasan kebiasaan pengeluaran: hari paling boros, kategori paling besar, tren, dan prediksi tanggal habis.
- **OCR struk** — foto struk atau QRIS, jumlah terisi sendiri. Diproses di HP, tidak diunggah.
- **Pengingat harian** — muncul saat aplikasi dibuka, bukan push.
- **Sinkronisasi antar perangkat** — data tersimpan di akunmu (Supabase) dan bisa dipakai di banyak perangkat. Login email atau Google.
- **Riwayat transaksi** — catat, lihat, hapus per item.

## Isi repo

| File | Isi |
|---|---|
| `index.html` | Landing page — kartu sambutan + tombol Gabung Waitlist / Masuk |
| `gabung.html` | Halaman waitlist — kalkulator jatah, fitur, FAQ, form waitlist |
| `aplikasi.html` | Aplikasi (login email/Google, mode demo tanpa akun) |
| `privasi.html` | Kebijakan privasi |

## Cara coba

1. Buka https://vinasabrina.github.io/sisa/
2. Isi form waitlist di halaman Gabung, tekan **Gabung dan langsung coba aplikasi**.
3. Kamu langsung masuk ke aplikasinya dan bisa mencatat pengeluaran (mode demo, tanpa akun), atau daftar dengan email/Google supaya datamu tersinkron.

## Status

MVP tahap validasi (tugas kelas). Form waitlist dikirim ke Google Sheets lewat Apps Script. Target validasi: minimal 30% pengunjung landing page daftar waitlist, 50 pendaftar, 20% bersedia interview lanjut.
