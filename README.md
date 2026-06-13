# DAFFA CELL v60

Aplikasi kasir dan manajemen transaksi DaffaCell.

## Cara Deploy ke GitHub Pages

1. Push repository ini ke GitHub
2. Masuk ke **Settings → Pages**
3. Source: **Deploy from a branch**
4. Branch: **main** → folder: **/ (root)**
5. Klik **Save** → tunggu beberapa menit
6. Akses via: `https://<username>.github.io/<repo-name>/`

## Fitur
- Manajemen transaksi penjualan
- Rekap BON / piutang
- Laporan & Grafik keuangan
- Modal & Kinerja bisnis
- Modul Pinjaman
- Database Pelanggan
- Pengaturan lengkap

## Changelog v60
- ✅ Nama pembeli otomatis diformat Title Case (huruf kapital awal tiap kata)
  - Contoh: "budi santoso" → "Budi Santoso"
  - Mencegah duplikat nama akibat perbedaan huruf kapital
  - Migrasi otomatis data lama saat app dibuka
- ✅ Update semua versi app ke v60 (title, manifest PWA, SW cache, backup JSON)

## Changelog v59
- ✅ Tambah sumber dana "Lunas Belum TF" di form transaksi
  - Saat transaksi Lunas dari kas kasir, otomatis masuk saldo Belum TF
  - Jika pelanggan Pinjam & sumber dana dari Lunas Belum TF → saldo berkurang
  - Rincian sumber dana tampil saat download laporan
- ✅ Normalisasi nama pelanggan (case-insensitive)
- ✅ Fix false positive Windows Defender
