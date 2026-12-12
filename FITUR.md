# Buku Kas Devy: Rekap Aplikasi

**Pemilik:** Ibu Devy Sylvya (akun GitHub `teachdev-sylvya`)
**Alamat aplikasi:** https://teachdev-sylvya.github.io/BukuKas/
**Repo:** `teachdev-sylvya/BukuKas`
**Status:** dipakai harian di HP (Android), tablet Samsung Tab S9, dan laptop. Rekap ini berlaku per 12 Desember 2026.

## 1. Gambaran singkat

Buku Kas Devy adalah aplikasi **pencatatan keuangan rumah tangga pribadi**. Setiap hari Ibu Devy cukup mencatat pemasukan, pengeluaran, pindah dompet, atau investasi. Setelah itu aplikasi otomatis:

- mengelompokkan transaksi per kategori,
- menghitung saldo setiap rekening dan e-wallet,
- membuat laporan harian, mingguan, bulanan, dan tahunan beserta grafiknya,
- menghitung total aset dan kekayaan bersih,
- memperkirakan **zakat mal** (nisab 85 g emas, haul 1 tahun hijriah).

## 2. Teknologi dan cara kerja

- **Satu file `index.html`** (HTML + CSS + JavaScript murni, tanpa framework atau library), sekitar 900 baris. Dihosting di **GitHub Pages**.
- **PWA**: `manifest.json` dan `sw.js` (service worker, network-first untuk halaman). Bisa dipasang ke layar utama HP atau sebagai aplikasi desktop, dan tetap bisa dibuka saat offline. Versi cache saat ini `bukukas-devy-v25`. Naikkan angkanya setiap ada pembaruan.
- **Ikon**: gambar ilustrasi muslimah berhijab ungu dengan kalkulator, laptop, kucing, dan celengan, kiriman Ibu Devy sendiri (`icon-*.png`). Jangan diganti dengan ikon buatan sendiri.
- **Penyimpanan**: `localStorage` (kunci `bukukas-devy`). Semua isian **tersimpan otomatis**.
- **Sinkron antarperangkat**: lewat **GitHub Gist privat** (file `bukukas-devy.json`) memakai token GitHub berizin *gist*. Token yang sama juga dipakai aplikasi Jejak Hijrah. Aturan sinkron:
  - Data dengan `updatedAt` paling baru yang menang.
  - Ada pilihan "Pakai data perangkat ini" atau "Ambil data dari akun".
  - **Riwayat data**: semua versi gist bisa dilihat dan dipulihkan.
  - Salinan lokal data sebelum ditimpa disimpan di `bukukas-devy-prev`.
- **Urungkan (undo)**: setiap perubahan bisa dibatalkan, sampai 50 langkah, lewat tombol ↶ di atas atau di notifikasi.
- **Tombol kembali HP**: dari tab lain kembali ke Catat. Di Catat, perlu ditekan dua kali untuk keluar.
- **Cadangan**: unduh ke file `.json` dan pulihkan dari file.

## 3. Tampilan dan tema

- **Warna**: pastel lavender mengikuti ikon. Latar `#f6f2fd`, ungu `#7b5cc7`, hijau pemasukan `#3f9a62`, pink-merah pengeluaran `#d9577a`, emas `#d99a12`. Ada mode gelap otomatis.
- **Huruf**: Nunito.
- **Header**: ikon, judul, status simpan, tombol Urungkan, dan ringkasan bulan ini (Masuk, Keluar, Saldo total dompet).
- **Menu bawah** (gaya aplikasi HP): **Catat · Laporan · Dompet · Aset · Zakat · Atur**.
- **Keypad angka sendiri** di HP dan tablet, dengan tombol 0, 00, 000, ⌫, C, dan Selesai, dipakai untuk semua isian nominal. Bisa diatur Otomatis, Selalu, atau Mati.

## 4. Fitur per menu

### Catat
Ada empat jenis transaksi:
1. **Pengeluaran**
   - Isian: nominal, catatan, kategori (otomatis dari kata di catatan), **sumber dana**, dan tanggal.
   - Opsional: **biaya admin** dan **tip**. Keduanya dicatat sebagai transaksi anak terpisah (kategori "Biaya admin bank" dan "Tip"), lalu ikut berubah atau terhapus bersama induknya.
2. **Pemasukan**: nominal, catatan, kategori, dompet tujuan ("Masuk ke"), dan tanggal.
3. **Pindah dompet**
   - Isian: dari dompet A ke dompet B, plus biaya admin opsional.
   - Cukup diisi sekali dan tercatat di kedua dompet: ↑ keluar di A, ↓ masuk di B.
   - Tidak mengubah kekayaan, dan tidak dihitung sebagai pemasukan/pengeluaran total.
4. **Investasi**
   - Untuk membeli logam mulia (gram), perhiasan emas (gram + karat), atau deposito/investasi lain.
   - Saldo dompet berkurang, lalu otomatis menjadi aset di tab Aset. Tidak dihitung sebagai pengeluaran.

Fitur tambahan di Catat:
- **Catatan lampau**: kalau tanggal sebelum hari ini, otomatis dicentang "tidak mengubah saldo". Transaksinya tetap masuk laporan, tapi saldo dompet sekarang tidak berubah.
- Daftar transaksi per tanggal dengan tombol Ubah dan Hapus. Saat diubah, tanggal transaksi anak (admin/tip) ikut berganti.
- Kategori **Tol** otomatis memilih dompet E-money.

### Laporan
- Pilihan periode **Harian, Mingguan, Bulanan, Tahunan** dengan navigasi ◀ ▶.
- **Filter "Tampilkan dompet"**: semua dompet atau satu dompet tertentu. Kalau satu dompet dipilih, pindah dompet ikut dihitung sebagai pemasukan (dompet tujuan) atau pengeluaran (dompet asal).
- Ringkasan: Pemasukan, Pengeluaran, Selisih, perbandingan dengan periode lalu, dan catatan investasi.
- Sub-tab:
  - **Grafik**: batang masuk vs keluar, plus rincian per hari atau per bulan. Di mode tahunan, ketuk bulan untuk membuka bulan itu.
  - **Kategori**: donat pengeluaran dan pemasukan. Ketuk bagian donat untuk melihat rincian (jumlah, total, rata-rata, transaksi terbesar, dan daftarnya).
  - **Tren**: grafik garis 12 bulan untuk sampai 4 kategori (bawaan: Listrik, Air, Gas), dengan ▲▼% dibanding bulan sebelumnya.
  - **Dompet**: rekap masuk, keluar, dan saldo ± per dompet, dikelompokkan Tunai / Bank / E-wallet. Ketuk dompet untuk rinciannya.
  - **Transaksi**: semua transaksi dalam periode.

### Dompet
- Dompet bawaan: **Tunai, BJB, Mandiri, BCA, OVO, ShopeePay, GoPay, i.saku, E-money**. Bisa tambah, ubah, atau hapus.
- Setiap dompet punya **saldo awal + tanggal**. Saldo berjalan = saldo awal ± semua transaksi sejak tanggal itu.
- **Mutasi**: tampilan seperti buku tabungan, dengan saldo berjalan di setiap transaksi.
- **⟳ Update saldo dompet**: isi saldo asli setiap dompet. Selisihnya otomatis dicatat sebagai **Pengeluaran tak tercatat** atau **Pemasukan tak tercatat** (penanda `adj:1`). Gunanya untuk menyeimbangkan saldo kalau lupa mencatat.
- Tombol pintas Pindah dana.

### Aset
- Kekayaan bersih = saldo semua dompet + aset lain − hutang.
- Jenis aset: emas/logam mulia (gram × harga emas), perhiasan (gram × karat/24 × harga emas), tabungan haji, deposito/investasi, piutang, rumah/tanah, kendaraan, lainnya, dan hutang/cicilan.
- Aset dari menu Investasi muncul otomatis.
- Ada peringatan kalau berat atau harga emas kosong. Kalau kosong, nilai memakai harga beli.

### Zakat mal
- Isian harga emas per gram (bawaan Rp2.500.000). **Nisab = 85 g emas.**
- Harta yang dihitung adalah saldo dompet dan aset yang dicentang "masuk hitungan zakat", dikurangi hutang jatuh tempo.
- Opsi menghitung **hanya harta yang sudah haul (354 hari)**.
- Ada meter capaian nisab dan nominal zakat 2,5%.
- Tombol **Catat pembayaran zakat** membuat transaksi pengeluaran dengan kategori Zakat.

### Atur
- Sinkron GitHub (sambungkan, sinkron sekarang, pilih data mana yang dipakai, riwayat data dan pemulihan).
- Unduh dan pulihkan cadangan.
- Pengaturan keypad angka.
- Tombol **Muat versi terbaru**.

## 5. Kategori

**Pengeluaran**
- Makan & minum
- Tagihan: Listrik, Air, Gas, Tagihan lain
- Belanja rumah
- Transportasi, Tol
- Pulsa & internet
- Pendidikan & kuliah
- Kesehatan
- Anak
- Nafkah orang tua
- Sedekah & infaq, Zakat
- Olahraga
- Cicilan & hutang
- Biaya bank: Biaya admin bank, Pajak bank, Tip
- Hotel & penginapan
- Pakaian & pribadi
- Pengeluaran tak tercatat
- Lainnya

**Pemasukan**, dikelompokkan:
- *Devy*: Gaji Devy, Sertifikasi Devy (cair tiap bulan), Insentif Devy, Lainnya Devy
- *Pak Akbar*: Gaji Pak Akbar, Bonus Pak Akbar
- *Lainnya*: Hadiah/pemberian, Usaha/jualan, Bunga bank, Investasi/bagi hasil, Pemasukan tak tercatat, Lainnya

Kategori terpilih otomatis dari kata kunci di catatan, memakai sistem skor. Contoh: "gaji pak akbar" masuk ke Gaji Pak Akbar, sedangkan "gaji" saja masuk ke Gaji Devy.

## 6. Struktur data (`localStorage` / gist)

```json
{
  "tx": { "2026-11": [ {
      "id": "…", "d": "2026-11-28",
      "t": "out | in | tf | inv",
      "n": 50000, "k": "Kategori", "a": "idDompetAsal", "b": "idDompetTujuan (tf)",
      "c": "catatan", "m": "Tunai | Transfer bank | E-wallet",
      "adm": 0,  "ln": "id induk (untuk admin/tip)", "x": true,
      "adj": 1,  "j": "emas | perhiasan | invest", "g": 5, "kr": 24, "z": true
  } ] },
  "akun": [ { "id": "bca", "nm": "BCA", "j": "kas | bank | ewallet", "awal": 1000000, "tgl": "2026-11-01", "z": true } ],
  "aset": [ { "id": "…", "nm": "…", "j": "emas | perhiasan | haji | invest | piutang | properti | kendaraan | lain | hutang", "n": 0, "g": 0, "kr": 24, "s": "tanggal", "z": true } ],
  "set":  { "emas": 2500000, "haul": true, "lastA": "bca", "addEmoney": 1 },
  "updatedAt": 1764200000000
}
```

Arti singkatan:
- `x`: catatan lampau, tidak memengaruhi saldo
- `ln`: transaksi anak (admin/tip) yang menempel ke induknya
- `adj`: penyesuaian saldo
- `z`: ikut dihitung zakat

## 7. Preferensi Ibu Devy (penting untuk aplikasi lain)

- **Selalu simpan otomatis** dan sediakan **Urungkan/Hapus**.
- Bahasa Indonesia santai. Sapaan **"Ibu Devy"**.
- Tampilan ramah HP; dipakai di HP, tablet, dan laptop.
- Ikon memakai gambar milik Ibu Devy, bukan buatan sendiri.
- Tema pastel lembut (lilac, biru, pink, peach, mint), bukan warna mencolok.
- Aplikasi diunggah langsung ke repo GitHub miliknya, dan pembaruan dimuat lewat tombol "Muat versi terbaru".
