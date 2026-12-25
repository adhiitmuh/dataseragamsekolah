# Sistem Penjahit Seragam Sekolah

Satu file `index.html` (+ `app-penjahit.html`), Firebase compat, data di project **harmoni-indonesia** (`toko/{tokoId}/main/data|config`, `shared/config`). Aturan kerja: lihat `harmoni-indonesia/CLAUDE.md`.

## Toko
- `harmoni_indonesia`, `harmonis_sentral` — data operasional (orders, pengambilans kain, sesi, setoran, pembayaran). Penjahit & master produk di `shared/config`.
- Owner masuk sebagai role 'admin' + `currentUserData._isOwner`. Pilihan "👑 Harmonis Mandiri Utama" (value `hmu`) di Toko Aktif hanya ditambahkan untuk Owner dan membuka halaman HMU tanpa mengganti `currentToko`.

## 👑 Harmonis Mandiri Utama (khusus Owner) — menu `#nav-hmu`, halaman `page-hmu`
- Model: penjahit HMU (Asrul, Roni — `cfg.tukang`, bawaan `HMU_TUKANG_BAWAAN`) dibayar UPAH KERJA per pcs; kain disediakan Bapak (diambil dari HI/HS). Barang jadi masuk toko lewat "penyetor ke toko" (penjahit di catatan toko, mis. Bahri di HS — `cfg.penjahit[tokoId]=[id]`).
- Data `toko/harmonis_mandiri_utama/main/data` (rules: hanya Owner): tukang[{id,nama}], upah{produk:{ukuran:rp}}, potong[{id,tukangId,tanggal,produk,items,catatan,batal}] (hasil potongan/kerjaan diberikan — tanpa upah), setor[{id,tukangId,tanggal,produk,items:{ukuran:qty},tujuan,catatan,batal}] (barang jadi — dasar upah), kainMasuk[{id,tukangId,tanggal,jenis,yard,asal,batal}], bayar[{id,tukangId,tipe:'bayar'|'kasbon',jumlah,tanggal,batal}], bagi{tokoId:{mitra,persen}}, penjahit, nextId. Field lama `harga`/`kain` dibiarkan.
- Tab: 📊 Ringkasan & bagi hasil (per toko: bersih dari toko = setoran penyetor × harga toko − kain & bahan dari toko; keuntungan = bersih − upah setoran HMU tujuan toko itu; bagi `cfg.bagi`, bawaan HS Bahri 50%), ✂️ Potongan & 🧾 Setoran (`hmuFormKerja(mode)`, form grid per ukuran, tampil 'belum disetor' per ukuran), laporan: potongan − setoran = belum disetor; kain terpakai dihitung dari potongan (kalau ada) else setoran, 🧵 Kain masuk (kontrol: diterima vs pemakaian standar `PRODUK_DATA.sizes[].kain`), 📒 Laporan penjahit (upah − kasbon − bayar = sisa), 💰 Upah (isi cepat rentang No., preset catatan Asrul), 🪡 Penjahit.
- Nilai barang HMU di harga toko terbaru: `hmuHargaToko(tid,produk,ukuran)` = hargaCustomPenjahit penyetor (toko/{tid}/main/config) → hargaModalOverride toko → modal Master Produk; tampil di form & riwayat 🧾 dan baris "Perkiraan" di Ringkasan. Kain standar pakai `db.kainOverride` lalu Master Produk.
- Tautan isian siap `?hmu=<base64url JSON {potong:[...sama], setor:[{penjahit,tanggal,produk,tujuan,items:{no:qty},catatan}], kain:[{penjahit,tanggal,jenis,yard,asal,catatan}]}>` (khusus Owner): mengisi form 🧾/🧵 tanpa menyimpan — Owner memeriksa lalu menekan Simpan (Claude tidak menulis data). Parameter dihapus dari alamat setelah dibaca.
- Master Produk: seed `laricci-2026-12-ulang` (hanya Admin/Owner) menambah ulang 5 produk Laricci bila hilang dari `shared/config.produkData`.
- Model penjahit HMU (`tukang.model`, `hmuModel`): 'upah' (Asrul — upah kerja, kain dari Bapak = kontrol saja) · 'beli' (Roni, bawaan bila nama Roni — seperti penjahit toko: dibayar harga per pcs `cfg.upahT[tukangId][produk][ukuran]` tanpa fallback, kain dipotong yard × harga ke penjahit (`kainMasuk.hargaJual` → `cfg.kain[jenis]` → Famatex 41.000 / Laricci 41.500); selisih = jahit (harga toko − harga Bapak) + kain (harga ke penjahit − harga toko `kainMasuk.hargaToko`)). `hmuUpah(n,u,tid)`: tabel khusus → (model upah) `cfg.upah` bawaan.
- `tukang.link[tokoId] = id penjahit toko`: setoran & pengambilan kain penjahit HMU itu dibaca otomatis dari catatan toko (`hmuSetorBaris`/`hmuKainBaris`, `otomatis:true`) dan ikut sisi toko (`hmuToko`). Ringkasan: keuntungan = bersih toko − dibayar ke penjahit (tujuan toko) + potongan kain penjahit beli-kain (asal toko).
- Kartu Portal membuka `?toko=harmoni_indonesia|harmonis_sentral`; dihormati untuk Admin/Owner, staf tetap tokonya sendiri. HMU tidak bisa dibuka lewat `?toko=`.

## Produk khusus Owner per penjahit
- `penjahit.produkKhusus` (subset `produkList`, di `shared/config`): dikerjakan penjahit tapi disembunyikan dari staf/admin. Semua daftar produk penjahit lewat `produkPenjahit(p)` (Owner = semua, selain Owner = tanpa produk khusus). Form penjahit: kotak 🔒 per produk hanya untuk Owner; saat staf menyimpan, produk khusus dipertahankan (`_produkKhususTersembunyi`).
- Harga custom penjahit: tombol "📋 Samakan dengan harga penjahit" (`salinHargaCustom`) mengisi isian dari `hargaCustom` penjahit lain di toko aktif (kosong = standar); tersimpan setelah Simpan.

## Harga penjahit per toko → harga_penjahit/{toko}
- `lamaJahit` {hari, pcs, produk:{nama:hari}} = `hitungLamaJahit(data toko)`: tanggal order → tanggal setoran (produk+ukuran sama dalam sesi), median tertimbang qty, setoran 12 bln terakhir (0–180 hari). Dipakai Stok Manager sebagai lama kirim supplier PENJAHIT SERAGAM SEKOLAH.
- `terbitkanHargaPenjahit()` (Admin/Owner, 3 dtk setelah login & setiap saveDB shared/config): {h:{produk:{ukuran:modal}}} = modal Master Produk ditimpa `hargaModalOverride` toko. Hanya ditulis bila berubah. Dibaca Stok Manager (HI) & Analitik outlet mandiri (HS).

## Uji UI
- Playwright: origin `http://sr.test/`, stub compat `fb.js` (window.__DB__, window.__USER__).
