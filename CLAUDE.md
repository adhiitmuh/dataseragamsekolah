# Sistem Penjahit Seragam Sekolah

Satu file `index.html` (+ `app-penjahit.html`), Firebase compat, data di project **harmoni-indonesia** (`toko/{tokoId}/main/data|config`, `shared/config`). Aturan kerja: lihat `harmoni-indonesia/CLAUDE.md`.

## Toko
- `harmoni_indonesia`, `harmonis_sentral` — data operasional (orders, pengambilans kain, sesi, setoran, pembayaran). Penjahit & master produk di `shared/config`.
- Owner masuk sebagai role 'admin' + `currentUserData._isOwner`. Pilihan "👑 Harmonis Mandiri Utama" (value `hmu`) di Toko Aktif hanya ditambahkan untuk Owner dan membuka halaman HMU tanpa mengganti `currentToko`.

## 👑 Harmonis Mandiri Utama (khusus Owner) — menu `#nav-hmu`, halaman `page-hmu`
- Bapak memasok barang jadi ke HI & HS lewat penjahit Bapak. Data dibaca (hanya baca) dari kedua toko: setoran (items + extraItems) & pengambilans (kainItems) milik penjahit yang dicentang per toko.
- Selisih jahit = qty disetor × (harga toko − harga penjahit Bapak[produk][ukuran]); selisih kain = yard × (harga jual kain ke penjahit − hargaKain di catatan toko). Bawaan harga jual: Famatex 41.000, Laricci 41.500 (Laricci = tanpa selisih karena toko juga 41.500).
- Pengaturan di `toko/harmonis_mandiri_utama/main/data` {penjahit:{tokoId:[id]}, harga:{produk:{ukuran:harga}}, kain:{jenis:harga}} — rules: hanya Owner (`bolehToko` di firestore.rules repo harmoni-indonesia).
- Tab 📒 Laporan penjahit (`hmuHitungPenjahit`, per penjahit, filter bulan/toko): Yang Bapak bayar = upah (setor × harga penjahit Bapak) − kain × harga jual ke penjahit − bahan lain (grandTotal − nilai kain, diteruskan tanpa selisih) − kasbon/bayar Bapak; Dari toko = setor × harga toko − kain toko − bahan lain − pembayaran toko (db.pembayaran toko, tidak batal; kasbon hanya yang belum lunas); Keuntungan = selisih jahit + kain. Bayar/kasbon Bapak di `cfg.bayar[]` {id, penjahitId, tipe, jumlah, tanggal, catatan, batal} + `nextBayarId`.
- Tab 🤝 Bagi hasil: keuntungan per toko × `cfg.bagi[tokoId]` {mitra, persen}. Bawaan HS = Bahri 50% (`HMU_BAGI_BAWAAN`); HI belum ditentukan = 100% Bapak.
- Kartu Portal membuka `?toko=harmoni_indonesia|harmonis_sentral`; dihormati untuk Admin/Owner, staf tetap tokonya sendiri. HMU tidak bisa dibuka lewat `?toko=`.

## Produk khusus Owner per penjahit
- `penjahit.produkKhusus` (subset `produkList`, di `shared/config`): dikerjakan penjahit tapi disembunyikan dari staf/admin. Semua daftar produk penjahit lewat `produkPenjahit(p)` (Owner = semua, selain Owner = tanpa produk khusus). Form penjahit: kotak 🔒 per produk hanya untuk Owner; saat staf menyimpan, produk khusus dipertahankan (`_produkKhususTersembunyi`).
- Harga custom penjahit: tombol "📋 Samakan dengan harga penjahit" (`salinHargaCustom`) mengisi isian dari `hargaCustom` penjahit lain di toko aktif (kosong = standar); tersimpan setelah Simpan.

## Harga penjahit per toko → harga_penjahit/{toko}
- `lamaJahit` {hari, pcs, produk:{nama:hari}} = `hitungLamaJahit(data toko)`: tanggal order → tanggal setoran (produk+ukuran sama dalam sesi), median tertimbang qty, setoran 12 bln terakhir (0–180 hari). Dipakai Stok Manager sebagai lama kirim supplier PENJAHIT SERAGAM SEKOLAH.
- `terbitkanHargaPenjahit()` (Admin/Owner, 3 dtk setelah login & setiap saveDB shared/config): {h:{produk:{ukuran:modal}}} = modal Master Produk ditimpa `hargaModalOverride` toko. Hanya ditulis bila berubah. Dibaca Stok Manager (HI) & Analitik outlet mandiri (HS).

## Uji UI
- Playwright: origin `http://sr.test/`, stub compat `fb.js` (window.__DB__, window.__USER__).
