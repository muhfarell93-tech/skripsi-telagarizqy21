# SISTEM INFORMASI PENGOLAHAN DATA TRANSAKSI KEUANGAN BERBASIS WEB PADA TELAGA RIZQY 21

<p align="center">
  <img src="assets/screenshots/00_logo_fikom_um_metro.jpeg" alt="Logo FIKOM Universitas Muhammadiyah Metro" width="160">
</p>

<p align="center">
  <strong>Laporan Tugas Akhir / Skripsi - Program Studi S1 Ilmu Komputer</strong><br>
  <strong>Fakultas Ilmu Komputer (FIKOM) - Universitas Muhammadiyah Metro</strong>
</p>

<p align="center">
  <a href="https://skripsi-telagarizqy21.vercel.app"><img src="https://img.shields.io/badge/Vercel_Hosting-Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel Live"></a>
  <a href="https://kilometers-treated-recruitment-neutral.trycloudflare.com"><img src="https://img.shields.io/badge/Cloudflare_Tunnel-Active_Server-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Tunnel"></a>
  <img src="https://img.shields.io/badge/Laravel-10.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Database-MariaDB_/_MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Payment-Midtrans_QRIS-002B49?style=for-the-badge" alt="Midtrans QRIS">
</p>

---

## 👨‍🎓 Identitas Peneliti & Pembimbing

| Atribut | Keterangan Akademik |
| :--- | :--- |
| **Nama Mahasiswa** | **M. FAHRUL RAJAB FIRDAUS** |
| **NPM** | **24430011** |
| **Kelas** | **SCD 2** |
| **Program Studi** | S1 Ilmu Komputer |
| **Fakultas** | Fakultas Ilmu Komputer (FIKOM) |
| **Perguruan Tinggi** | Universitas Muhammadiyah Metro |
| **Dosen Pengampu / Pembimbing** | **Dedi Irawan, M.T.I** |
| **Tahun Akademik** | 2026 |

---

## 🌐 Tautan Akses Live Sistem

Sistem informasi ini telah dikonfigurasi untuk pengujian online dan dapat diakses melalui tautan berikut:
* **Production Hosting Vercel:** [https://skripsi-telagarizqy21.vercel.app](https://skripsi-telagarizqy21.vercel.app)
* **Cloudflare Tunnel Gateway:** [https://kilometers-treated-recruitment-neutral.trycloudflare.com](https://kilometers-treated-recruitment-neutral.trycloudflare.com)
* **Repositori GitHub Resmi:** [https://github.com/muhfarell93-tech/skripsi-telagarizqy21.git](https://github.com/muhfarell93-tech/skripsi-telagarizqy21.git)

---

## BAB I. PENDAHULUAN

### A. Latar Belakang Masalah
Pemanfaatan teknologi komputer dalam pengolahan data transaksi dan penyimpanan informasi merupakan kebutuhan esensial bagi unit usaha perdagangan barang dan jasa guna meningkatkan efektivitas serta efisiensi operasional. 

**Telaga Rizqy 21** merupakan badan usaha yang bergerak di bidang peternakan kambing dan pengolahan produk turunan susu kambing, yang berlokasi di **Jl. Sepat No. 3 RT/RW: 27/11, Kelurahan Yosodadi, Kecamatan Metro Timur, Kota Metro, Lampung**. Unit usaha ini menyediakan aneka produk olahan bergizi tinggi seperti susu bubuk kemasan *Rizqiku* (varian rasa jahe, original, gula aren), susu kambing pasteurisasi aneka rasa buah dan kopi, susu murni segar perahan harian, hingga susu kemasan kotak *Fit Goat*. Konsumsi susu kambing memiliki khasiat nyata dalam menjaga kesehatan tulang, lambung, dan daya tahan tubuh sebagaimana ditegaskan dalam nilai-nilai kemanfaatan hasil ternak pada **QS. An-Nahl ayat 66**.

Berdasarkan hasil observasi dan praktik kerja lapangan (KKP), proses transaksi jual beli di Telaga Rizqy 21 selama ini masih mengandalkan kalkulator fisik dan pencatatan manual pada buku kas. Metode ini memicu beberapa kendala krusial:
1. **Risiko Kesalahan Pencatatan (*Human Error*):** Staf kasir berisiko salah membaca kode barang atau nominal harga saat antrean ramai.
2. **Ketiadaan Bukti Pembayaran Digital:** Tidak tersedianya struk transaksi otomatis menyulitkan audit dan rekonsiliasi kas.
3. **Ketidaksiapan Manajemen Stok:** Habisnya persediaan produk olahan susu seringkali tidak terdeteksi secara dini oleh pemilik usaha.
4. **Keterlambatan Pelaporan Keuangan:** Rekapitulasi penjualan dan perhitungan laba kotor di akhir bulan memakan waktu lama dan rentan kekeliruan.

Oleh karena itu, dikembangkan penelitian berjudul **"SISTEM INFORMASI PENGOLAHAN DATA TRANSAKSI KEUANGAN BERBASIS WEB PADA TELAGA RIZQY 21"** untuk menghadirkan otomasi kasir Point of Sale (POS), pencatatan transaksi terintegrasi ke basis data, bukti bayar faktur/struk, dan laporan finansial *real-time*.

### B. Rumusan Masalah
Bagaimana merancang dan membangun Aplikasi Sistem Informasi Transaksi Keuangan berbasis Web pada Telaga Rizqy 21 yang mampu mengotomatisasi perhitungan transaksi, mengamankan rekaman data finansial, serta menyajikan laporan keuangan secara cepat, akurat, dan terstruktur?

### C. Batasan Masalah
1. Sistem dirancang berbasis web menggunakan framework modern dengan bahasa pemrograman **PHP 8.1+**, format visual **CSS3 / Tailwind CSS**, basis data **MariaDB / MySQL** yang dikelola via PhpMyAdmin, serta diuji menggunakan peramban **Google Chrome**.
2. Metode pengembangan sistem menerapkan siklus **System Development Life Cycle (SDLC)** dengan metode pengujian fungsionalitas **Black-box Testing**.
3. Sistem difokuskan pada pengolahan data transaksi penjualan kasir (*Point of Sale*), pencatatan arus kas operasional, dan manajemen inventaris stok produk di Telaga Rizqy 21.

### D. Tujuan Penelitian
1. Merancang dan membangun aplikasi kasir POS dan manajemen finansial yang mengefisienkan proses perhitungan dan pencatatan transaksi secara online.
2. Menyimpan data transaksi secara terpusat pada basis data relasional guna memudahkan pencarian data, pencetakan faktur/struk belanja, serta pembuatan laporan laba-rugi otomatis.
3. Meningkatkan performa staf kasir dan pemilik usaha dalam melayani konsumen serta memonitor perkembangan bisnis peternakan.

### E. Manfaat Penelitian
* **Bagi Program Studi:** Menjadi referensi akademik dan studi perancangan perangkat lunak manajemen transaksi keuangan UMKM di lingkungan Program Studi S1 Ilmu Komputer FIKOM UM Metro.
* **Bagi Penulis:** Mengimplementasikan ilmu rekayasa perangkat lunak, perancangan basis data lanjut, dan pemrograman web dalam bentuk produk nyata.
* **Bagi Telaga Rizqy 21:** Memodernisasi tata kelola kasir dan keuangan, mengamankan data transaksi, mempermudah konsumen bertransaksi via tunai maupun QRIS digital, serta mempercepat evaluasi laba-rugi usaha.

### F. Metodologi Penelitian
Penelitian ini menggunakan pendekatan **kualitatif deskriptif** dengan tahapan pengumpulan data:
* **Observasi Lapangan:** Pengamatan langsung terhadap proses perahan susu, pengemasan, pelayanan kasir di gerai gerbang Telaga Rizqy 21 Metro Timur.
* **Wawancara:** Tanya jawab terarah dengan pemilik usaha (*Owner*) dan staf kasir terkait kendala pembukuan manual.
* **Dokumentasi:** Pengumpulan data fisik nota belanja, rekapitulasi penjualan buku kas harian, dan arsip legalitas izin edar.
* **Studi Pustaka:** Pendalaman literatur akademik terkait pemodelan basis data relasional, framework web, integrasi payment gateway, dan evaluasi pengujian perangkat lunak.

### G. Sistematika Penulisan
Sesuai Pedoman Penulisan Karya Ilmiah (PPKI) Universitas Muhammadiyah Metro:
* **BAB I PENDAHULUAN:** Latar belakang, rumusan masalah, batasan masalah, tujuan, manfaat, metode penelitian, dan sistematika laporan.
* **BAB II LANDASAN TEORI:** Tinjauan pustaka konsep sistem informasi, perancangan database relasional, Point of Sale, framework web, dan metode pengujian blackbox.
* **BAB III ANALISIS SISTEM:** Profil usaha Telaga Rizqy 21, analisis proses bisnis manual yang sedang berjalan, analisis kebutuhan fungsional dan non-fungsional, serta pemodelan diagram alur kerja.
* **BAB IV PERANCANGAN DAN IMPLEMENTASI:** Desain basis data (ERD & skema tabel), perancangan antarmuka antarmuka (*UI/UX*), implementasi koding, dan pengujian sistem.
* **BAB V PENUTUP:** Kesimpulan pencapaian penelitian dan saran pengembangan sistem pada masa mendatang.

---

## 👥 MATRIKS PENGGUNA DAN ENTITAS SISTEM (20 DATA DUMMY PER ENTITAS)

Dokumen ini memuat **100 data simulasi (*dummy*)** yang terdistribusi ke dalam 5 matriks entitas sistem secara lengkap dan konsisten.

### 1. Matriks Administrator (20 Data Dummy: ADM-001 s/d ADM-020)
*Fungsi: Memetakan pengelola manajerial, administrator basis data, auditor keuangan, dan penanggung jawab operasional.*

| ID / Kode | Nama Pengguna | Peran & Tanggung Jawab | Tugas / Aktivitas | Hak Akses | Informasi yang Dibutuhkan | Interaksi Entitas |
|:---:|:---|:---|:---|:---:|:---|:---|
| **ADM-001** | M. Fahrul Rajab Firdaus | Super Admin & Developer | Maintenance server, database MariaDB, Cloudflare, dan integrasi API Midtrans | *Full Access* | Kredensial root server, error log, API Key | Seluruh tabel sistem |
| **ADM-002** | H. Ahmad Rizqy Pratama | Pemilik Usaha (*Owner*) | Monitor omzet penjualan, analisis laba rugi bulanan, otorisasi modal | Read Laporan + Otorisasi | Rekapitulasi laba rugi, grafik omzet harian | Manajer Keuangan & Kasir |
| **ADM-003** | Siti Nurhaliza, S.E. | Manajer Keuangan | Rekapitulasi kas masuk harian, pencatatan beban operasional, rekonsiliasi kasir | CRUD Modul Keuangan | Kuitansi belanja, mutasi bank harian | Kasir & tabel `pengeluarans` |
| **ADM-004** | Bayu Setiawan | Admin Gudang & Stok | Kontrol stok susu perah, susu bubuk, pasteurisasi, dan verifikasi tanggal kadaluarsa | CRUD Modul Produk | Volume perah harian, stok fisik kemasan | Pemasok & Kasir POS |
| **ADM-005** | Dian Kusuma Wardani | Supervisor Outlet | Manajemen shift kerja kasir, audit selisih kas, verifikasi pembatalan transaksi | CRUD Kasir + Monitor POS | Jam kerja kasir, histori transaksi harian | Kasir (`users`) & `transaksis` |
| **ADM-006** | Rahmat Triyono, S.Kom. | Admin Database & Backup | Backup rutin berkala, optimasi tabel relasional, pengawasan keamanan basis data | Akses Penuh Database | Kapasitas penyimpanan DB, file backup .sql | Tabel `telagarizqy21_db` |
| **ADM-007** | Ratna Dewi Sartika | Admin Pemasaran & Promo | Konfigurasi diskon paket bundle (Trio Segar, Paket Keluarga), update harga promo | CRUD Promo & Harga Jual | Tren penjualan produk terlaris, margin laba | Tabel `produks` & Pelanggan |
| **ADM-008** | Agus Prasetya | Admin Logistik Kemasan | Monitoring ketersediaan botol HDPE 250ml, pouch bubuk, stiker label halal | Read Produk + CRUD Beban | Sisa stok botol kosong, jadwal kirim vendor | Supplier botol & staf gudang |
| **ADM-009** | Wulandari Fitriani | Auditor Keuangan Internal | Memeriksa kesesuaian fisik uang kas di laci dengan data rekapitulasi sistem | Read Laporan & Audit Log | Struk belanja fisik asli, invoice pembatalan | Kasir & `detail_transaksis` |
| **ADM-010** | Hendra Kurniawan | Supervisor Produksi | Mengatur formulasi rasa (jahe, gula aren), mencatat biaya bahan baku perah | Update Stok & Input Biaya | Volume susu segar siap olah, takaran rempah | `produks` & `pengeluarans` |
| **ADM-011** | Novita Anggraini | Admin Customer Service | Mengelola database reseller loyal, menangani komplain kendala pembayaran QRIS | Read Transaksi + Update Konsumen | No. Invoice, resi mutasi transfer pembeli | Konsumen & payment gateway |
| **ADM-012** | Irfan Fauzan | Teknisi IT & Hardware | Pemeliharaan komputer kasir, printer thermal 58mm, barcode scanner, router | Akses Konfigurasi Perangkat | Alamat IP printer kasir, port server 8000 | Mendukung kasir harian |
| **ADM-013** | Sri Mulyani | Verifikator Kas Kecil | Memeriksa validitas bon pembelian es batu, kantong plastik, dan pakan sebelum diinput | Create/Update Draft Pengeluaran | Nota bon belanja toko fisik | Kasir & `pengeluarans` |
| **ADM-014** | Dimas Bagus Saputra | Trainer Staf Kasir | Memberikan orientasi penggunaan modul kasir POS bagi staf yang baru bertugas | CRUD Data Simulasi Kasir | SOP operasional kasir, katalog sampel | Staf kasir baru |
| **ADM-015** | Tri Wahyuni | Admin Member & Grosir | Mendaftarkan member baru, mengelola batasan minimal belanja grosir reseller | CRUD Master Pelanggan | Identitas pembeli (Nama, WA, Alamat) | Pelanggan & Kasir POS |
| **ADM-016** | Fikri Ramadhan | Rekonsiliasi Bank | Mencocokkan mutasi saldo rekening BCA/Mandiri dengan settlement Midtrans | Read Pembayaran Digital | Laporan mutasi bank penampung | `pembayaran_gateways` |
| **ADM-017** | Maya Safitri | Admin Pengendalian Mutu | Memeriksa tanggal kadaluarsa susu di etalase pendingin dan nonaktifkan item rusak | Update Status Aktif Produk | Tanggal perah, batas simpan chiller 7 hari | Update katalog `produks` |
| **ADM-018** | Dedi Hermanto | Koordinator Stand Luar | Mengatur stok display konsinyasi untuk bazar UMKM Pemkot Metro & Car Free Day | Order Konsinyasi & Read Stok | Jumlah alokasi stok pameran | Kasir Event & Gudang |
| **ADM-019** | Rina Kartika | Administrasi Dokumen Legal | Mengarsipkan surat izin edar P-IRT dan sertifikasi halal MUI | Read-Only Dokumen Outlet | Nomor izin edar P-IRT, masa sertifikasi | Tabel `outlets` |
| **ADM-020** | Joko Susilo | Admin Keamanan Sistem | Monitoring upaya login tidak sah, reset password staf kasir yang terlupa | Otoritas Reset Password & Sesi | Log upaya login gagal, alamat IP staf | Tabel `users` |

---

### 2. Matriks Kasir (*Point of Sale Operators*) (20 Data Dummy: KSR-001 s/d KSR-020)
*Fungsi: Petugas kasir garis depan yang melayani transaksi tunai, transfer, dan QRIS dinamis.*

| ID / Kode | Nama Pengguna | Peran & Penugasan | Aktivitas Utama | Hak Akses | Informasi yang Dibutuhkan | Interaksi Entitas |
|:---:|:---|:---|:---|:---:|:---|:---|
| **KSR-001** | Rian Hidayat | Kasir Senior (Shift Pagi) | Membuka shift pagi, melayani pembelian susu segar literan, hitung uang kas awal | Create Transaksi & Detail | Daftar harga produk, stok fisik, uang modal | Konsumen & `transaksis` |
| **KSR-002** | Anisa Rahmawati | Kasir Senior (Shift Sore) | Melayani penjualan sore, closing kasir, cetak rekapitulasi uang tunai fisik | Create Transaksi & Read Rekap | Total uang di laci, nota fisik nontunai | Konsumen & Manajer Keuangan |
| **KSR-003** | Dimas Anggoro | Kasir POS (Shift Pagi) | Scan barcode susu bubuk kotak, generate pembayaran QRIS dinamis di layar | Create Transaksi POS | Barcode produk, kode QRIS di monitor | Konsumen & Midtrans QRIS |
| **KSR-004** | Bella Amanda Putri | Kasir Gazebo Santai | Input pesanan minuman susu botol dingin aneka rasa untuk pengunjung saung | Create Transaksi POS | Varian rasa dingin, nomor gazebo pemesan | Konsumen saung santai |
| **KSR-005** | Fajar Nugroho | Kasir Khusus Akhir Pekan | Melayani transaksi cepat saat puncak kunjungan wisata keluarga Sabtu-Minggu | Create Transaksi Cepat | Daftar paket promo bundle keluarga | Wisatawan keluarga |
| **KSR-006** | Tiara Maharani | Kasir Langganan Warga | Melayani pembelian rutin harian susu segar perahan pagi dari warga sekitar | Create Transaksi Langganan | Data identitas langganan, volume liter | Warga sekitar Metro |
| **KSR-007** | Eko Prasetyo | Kasir Oleh-Oleh Sore | Melayani pembeli luar kota (susu bubuk kartonan), mencetak rincian struk | Create Transaksi & Cetak Struk | Rincian belanjaan, alamat pengiriman | Konsumen luar daerah |
| **KSR-008** | Nabila Shafa | Kasir Gazebo Mini (Part-Time) | Mengoperasikan tablet POS di area pendopo untuk susu pasteurisasi botol kecil | Create Transaksi Mobile | Stok minuman di showcase pendingin | Pengunjung santai |
| **KSR-009** | Wahyu Kurniawan | Kasir Stand Pameran | Melayani transaksi pada stand bazar luar outlet menggunakan sistem web portabel | Create Transaksi Mode Pameran | Akses internet web, daftar harga bazar | Server pusat & pembeli expo |
| **KSR-010** | Gita Permata Sari | Kasir Shift Pagi | Verifikasi bukti mutasi transfer m-banking dari pembeli grosir sebelum serah barang | Create Transaksi Transfer Bank | Bukti resi mutasi bank pembeli | Konsumen & Manajer Keuangan |
| **KSR-011** | Rendy Saputra | Kasir Shift Sore | Membantu pembeli lansia memilih varian susu kesehatan, mencetak bukti transaksi | Create Transaksi & Cetak Struk | Khasiat varian jahe/aren, total harga | Konsumen lansia |
| **KSR-012** | Putri Wulandari | Kasir Shift Siang | Mencatat pengeluaran darurat kasir (membeli es batu kristal tambahan) dari kas kecil | Create Beban Kasir & POS | Bukti nota es batu, saldo kas kecil | Tabel `pengeluarans` |
| **KSR-013** | Arya Wijaya | Kasir Baru (Training) | Menginput data belanja di bawah bimbingan supervisor agar tidak keliru | Create Transaksi Pendampingan | Kode singkatan menu, SOP pembatalan | Supervisor (`ADM-005`) |
| **KSR-014** | Maya Indah Lestari | Kasir Pembuka Toko | Memasang kertas struk thermal 58mm, cek printer kasir, cetak struk uji coba | Create Transaksi & Uji Alat | Kertas roll thermal, status printer | Kesiapan printer fisik |
| **KSR-015** | Ilham Ramadhan | Kasir Drive-Thru Motor | Melayani pemesanan cepat dari pengendara motor di depan outlet | Create Transaksi Cepat + QRIS | Varian minuman favorit siap ambil | Konsumen motor & QRIS |
| **KSR-016** | Salma Salsabila | Kasir Shift Sore | Verifikasi voucher kupon potongan harga dari selebaran resmi outlet | Create Transaksi (Input Diskon) | Kode unik voucher, ketentuan belanja | Konsumen & Admin Promo |
| **KSR-017** | Bagas Saputro | Kasir Kafe Malam | Melayani pemesanan susu seduh hangat (jahe merah/kopi aren) saat malam hari | Create Transaksi Minuman Hangat | Stok susu siap seduh, jahe merah | Pengunjung malam gazebo |
| **KSR-018** | Nur Aini | Kasir Pengganti (*Backup*) | Menjaga loket kasir saat jam istirahat siang agar antrean pembeli tetap lancar | Create Transaksi POS | Akun login resmi backup, stok terkini | Mengurai antrean pembeli |
| **KSR-019** | Reza Pratama | Kasir Pesanan WhatsApp | Mencatat pesanan pesan-antar lokal Kota Metro, cetak faktur untuk kurir antar | Create Transaksi (Pending COD) | Alamat pembeli, nomor WA pemesan | Kurir & Konsumen online |
| **KSR-020** | Dewi Anggun | Kasir Layanan Grosir | Menginput pembelian partai besar reseller dan menerbitkan faktur resmi | Create Transaksi Grosir | Data toko reseller, persentase diskon | Toko reseller & gudang |

---

### 3. Matriks Konsumen / Pelanggan (20 Data Dummy: CST-001 s/d CST-020)
*Fungsi: Memetakan karakteristik konsumen ritel, member kesehatan, apotek herbal, dan reseller grosir.*

| ID / Kode | Nama Konsumen | Profil / Tipe | Pola Pembelian Rutin | Metode Bayar | Kebutuhan Informasi | Interaksi Sistem |
|:---:|:---|:---|:---|:---:|:---|:---|
| **CST-001** | Budi Santoso | Member Reguler | Susu bubuk jahe untuk terapi pernapasan keluarga | Tunai | Struk bukti bayar, harga member | Dilayani oleh `KSR-001` |
| **CST-002** | Dr. Hendro Wicaksono | Kalangan Medis | Susu segar murni 1L dan kefir fermentasi tiap minggu | Scan QRIS | Barcode QRIS di monitor kasir | Verifikasi `pembayaran_gateways` |
| **CST-003** | Hj. Sulastri Indriani | Pemilik Apotek Herbal | Kulakan 20 kotak susu bubuk Rizqiku untuk apotek | Transfer Bank | Faktur grosir, nomor rekening resmi | Dilayani oleh `KSR-020` |
| **CST-004** | Rahmat Fauzi | Pengunjung Harian | Minuman susu botol pasteurisasi cokelat dingin di saung | Tunai | Pilihan rasa dingin, uang kembalian | Dilayani `KSR-004` |
| **CST-005** | drg. Maria Fransiska | Konsumen Terapi | Susu kolostrum gold & madu propolis imunitas | QRIS Dinamis | Info stok varian kolostrum | Riwayat tersimpan di DB |
| **CST-006** | Andi Kurniawan | Wisatawan Luar Daerah | Membeli Paket Trio Segar botolan untuk oleh-oleh | Tunai | Paket hemat oleh-oleh, total harga | Dicatat oleh `KSR-005` |
| **CST-007** | Dewi Lestari | Ibu Rumah Tangga | Susu bubuk gula aren untuk nutrisi balita | Tunai | Tanggal kadaluarsa kemasan | Dilayani oleh `KSR-002` |
| **CST-008** | Ir. Bambang Hermanto | Pensiunan (VIP) | Langganan susu murni perahan pagi setiap 2 hari | Tunai | Jadwal perah pagi, bukti langganan | Dilayani kasir pagi `KSR-006` |
| **CST-009** | Fitriani Ramadhani | Kantin Sekolah Sehat | Susu kotak Fit Goat UHT 200ml kartonan untuk murid | Transfer Bank | Diskon grosir kartonan, surat jalan | Berkoordinasi dengan gudang |
| **CST-010** | Agung Prasetya | Pelanggan Remaja | Susu matcha green tea & kopi aren botol dingin | QRIS GoPay | Tampilan QRIS valid pada layar | Webhook settlement otomatis |
| **CST-011** | Novita Sari | Terapi Lambung | Susu kambing murni & konsultasi varian asam lambung | Tunai | Brosur gizi, kuitansi pembelian | Menerima bukti bayar |
| **CST-012** | Wahyudi Pratama | Supir Travel Luar Kota | Susu dingin botol aneka rasa untuk bekal perjalanan | Tunai | Layanan cepat tanpa antre | Dilayani kasir cepat `KSR-015` |
| **CST-013** | Sri Wahyuningsih | Pengrajin Puding Susu | Membeli 5 liter susu murni mentah untuk bahan puding | Tunai | Jerigen susu murni higienis dingin | Kasir perah `KSR-006` |
| **CST-014** | Teguh Firmansyah | Member Fitness | Susu bubuk cokelat tinggi protein untuk pembentukan otot | QRIS | Kandungan protein pada label | Dilayani oleh `KSR-007` |
| **CST-015** | Rina Marlina | Koordinator Arisan | Paket Keluarga (bubuk + botol) untuk jamuan arisan | Tunai | Rincian hemat paket keluarga | Memotong kuantitas stok |
| **CST-016** | Dedi Sukamto | Warung Kelontong Desa | Kulakan 50 kotak susu bubuk untuk warung desa | Transfer Bank | Harga kulakan toko, stempel lunas | Reseller resmi gerai |
| **CST-017** | Citra Kirana | Mahasiswi Metro | Susu kurma madu dingin dinikmati sambil belajar di saung | QRIS ShopeePay | Kode WiFi yang tercetak pada struk | Tercatat di payment gateway |
| **CST-018** | Yusuf Bahtiar | Orang Tua Murid | Susu kotak UHT satuan untuk bekal anak sekolah | Tunai | Sedotan higienis pada kemasan | Transaksi kasir pagi |
| **CST-019** | Eni Kusuma | Panitia Reuni | Pesan 25 botol susu dingin untuk temu keluarga di gazebo | Tunai | Termos es pendingin, kwitansi acara | Koordinasi supervisor `ADM-005` |
| **CST-020** | Zainal Abidin | Jamaah Pengajian | Membeli rutin susu bubuk original per 2 minggu | Tunai | Info varian produk baru | Riwayat terekam di sistem |

---

### 4. Matriks Master Produk Olahan Susu (20 Data Dummy: PRD-001 s/d PRD-020)
*Fungsi: Katalog produk olahan susu kambing beserta kode, harga pokok penjualan (HPP), harga jual, dan stok minimum.*

| ID / Kode | Nama Produk | Kategori Olahan | Deskripsi & Kemasan | Harga Pokok (HPP) | Harga Jual | Keterkaitan Sistem |
|:---:|:---|:---|:---|:---:|:---:|:---|
| **PRD-001** | Susu Bubuk Rizqiku Jahe (250gr) | Bubuk Kotak | Seduh hangat rasa jahe merah penghangat badan | Rp 30.000 | Rp 35.000 | Kategori Bubuk & POS |
| **PRD-002** | Susu Bubuk Rizqiku Original (250gr) | Bubuk Kotak | Susu murni bubuk gurih alami (*produk terlaris*) | Rp 28.000 | Rp 35.000 | Produk terlaris di sistem |
| **PRD-003** | Susu Bubuk Rizqiku Gula Aren (250gr) | Bubuk Kotak | Manis alami gula aren organik ramah pencernaan | Rp 30.000 | Rp 37.000 | Kategori Bubuk & POS |
| **PRD-004** | Susu Bubuk Rizqiku Cokelat (250gr) | Bubuk Kotak | Cokelat nikmat kaya kalsium disukai anak | Rp 28.000 | Rp 35.000 | Kategori Bubuk & POS |
| **PRD-005** | Susu Segar Murni / Raw Milk (1 Liter) | Susu Murni Perah | Segar murni perahan pagi tanpa bahan pengawet | Rp 22.000 | Rp 30.000 | Stok perah harian |
| **PRD-006** | Susu Pasteurisasi Vanila (250ml) | Botol Siap Minum | Minuman susu dingin botol aroma vanila | Rp 11.000 | Rp 15.000 | Etalase pendingin kasir |
| **PRD-007** | Susu Pasteurisasi Stroberi (250ml) | Botol Siap Minum | Minuman susu dingin ekstrak stroberi segar | Rp 11.000 | Rp 15.000 | Etalase pendingin kasir |
| **PRD-008** | Susu Pasteurisasi Cokelat (250ml) | Botol Siap Minum | Susu dingin cokelat kental kaya nutrisi | Rp 11.000 | Rp 15.000 | Etalase pendingin kasir |
| **PRD-009** | Susu Kotak Fit Goat UHT (200ml) | Kemasan Kotak | Susu steril UHT kemasan karton higienis | Rp 8.000 | Rp 12.000 | Kategori UHT & Grosir |
| **PRD-010** | Susu Past. Kurma Madu (250ml) | Minuman Herbal | Perpaduan sari buah kurma dan madu alami | Rp 13.000 | Rp 18.000 | Chiller & Terapi Sehat |
| **PRD-011** | Susu Past. Matcha Green Tea (250ml) | Minuman Modern | Rasa teh hijau Jepang dengan antioksidan | Rp 12.000 | Rp 16.000 | Menu kafe saung |
| **PRD-012** | Susu Past. Kopi Gula Aren (250ml) | Minuman Kopi | Kopi robusta Lampung + susu kambing + aren | Rp 12.500 | Rp 17.000 | Menu favorit sore/malam |
| **PRD-013** | Susu Past. Melon Segar (250ml) | Botol Siap Minum | Aroma harum buah melon manis menyegarkan | Rp 11.000 | Rp 15.000 | Etalase pendingin kasir |
| **PRD-014** | Susu Kefir Probiotik Murni (250ml) | Fermentasi Alami | Susu fermentasi asam untuk saluran pencernaan | Rp 14.000 | Rp 20.000 | Konsumen medis & terapi |
| **PRD-015** | Susu Bubuk Madu Propolis (250gr) | Suplemen Imun | Susu bubuk kambing diperkaya getah lebah propolis | Rp 30.000 | Rp 38.000 | Pasokan apotek herbal |
| **PRD-016** | Susu Bubuk Kolostrum Gold (250gr) | Bubuk Premium | Kolostrum perahan awal tinggi imunoglobulin G | Rp 36.000 | Rp 45.000 | Produk eksklusif VIP |
| **PRD-017** | Paket Trio Segar (3 Botol Dingin) | Paket Promo | Bundle 3 botol: cokelat, vanila, dan stroberi | Rp 33.000 | Rp 42.000 | Memotong stok 3 botol |
| **PRD-018** | Paket Keluarga (2 Bubuk + 1L Murni) | Paket Hemat | Bundle 2 kotak bubuk + 1 liter susu segar | Rp 78.000 | Rp 92.000 | Memotong stok bubuk & segar |
| **PRD-019** | Susu Pasteurisasi Taro Ungu (250ml) | Botol Siap Minum | Varian talas taro wangi bertekstur lembut | Rp 12.000 | Rp 16.000 | Minuman santai saung |
| **PRD-020** | Susu Yogurt Stroberi (250ml) | Yogurt Botol | Yogurt probiotik kental rasa asam manis buah | Rp 14.000 | Rp 20.000 | Menu chiller kesehatan |

---

### 5. Matriks Mitra & Pemasok (*Suppliers & Partners*) (20 Data Dummy: SPL-001 s/d SPL-020)
*Fungsi: Vendor pakan ternak, botol kemasan, percetakan label, utilitas gerai, dan gateway pembayaran.*

| ID / Kode | Nama Vendor / Rekanan | Bidang Pasokan | Komoditas / Layanan yang Disuplai | Dokumen Pembelian | Keterkaitan Beban Sistem |
|:---:|:---|:---|:---|:---|:---|
| **SPL-001** | CV Pakan Makmur Lampung | Pakan Konsentrat | 2 ton pakan konsentrat protein khusus kambing perah | Surat Jalan & Invoice | Beban di `pengeluarans` |
| **SPL-002** | PT Prima Kemasan Jaya | Pabrik Botol Plastik | Botol plastik HDPE steril 250ml & 1L bertutup segel | Faktur Tagihan | Biaya kemasan kasir |
| **SPL-003** | Percetakan Metro Grafindo | Percetakan Stiker | Label stiker tahan air botol & kardus bubuk | Kuitansi Pembayaran | Beban promosi operasional |
| **SPL-004** | Petani Hijauan Metro Timur | Pakan Ternak Segar | Rumput odot & silase pakan hijauan 2 hari sekali | Nota Timbangan Hijauan | Kas kecil harian kasir |
| **SPL-005** | CV Alumindo Pack Sejahtera | Produsen Aluminium Foil | Pouch aluminium foil zipper kemasan bubuk | Faktur Bahan Baku | Stok logistik gudang |
| **SPL-006** | Toko Kimia Sanitasi Metro | Perlengkapan Kebersihan | Antiseptik *teat dip*, pembersih mesin perah | Bon Toko Kimia | Beban sanitasi kandang |
| **SPL-007** | PT PLN (Persero) ULP Metro | Utilitas Listrik | Pasokan daya 5.500 VA untuk chiller & mesin perah | Struk Token / Rekening | Beban operasional bulanan |
| **SPL-008** | Biznet Networks Metro | Penyedia Internet | Koneksi fiber optic stabil untuk server kasir & POS | No. Pelanggan ISP | Menjamin koneksi real-time |
| **SPL-009** | Pabrik Es Kristal Metro | Pemasok Es Kristal | Es batu kristal higienis untuk showcase pajangan | Nota Kirim Harian Kasir | Kas kecil kasir POS |
| **SPL-010** | Balai Veteriner Lampung | Uji Laboratorium Ternak | Uji berkala kesehatan kambing & sanitasi susu | Sertifikat Bebas Patogen | Quality control ternak |
| **SPL-011** | Petani Rempah Batanghari | Rempah Herbal Alami | Jahe merah emprit tua & gula aren cetak murni | Kuitansi Petani Herbal | Biaya bahan baku olahan |
| **SPL-012** | Apotek Medika Satwa Metro | Obat & Vitamin Hewan | Kalsium suntik, multivitamin, obat cacing ternak | Resep Dokter Hewan | Biaya kesehatan ternak |
| **SPL-013** | Distributor Kertas Lampung | Kertas Struk Kasir | Kertas roll thermal 58mm tidak mudah pudar | Faktur Pembelian Dus | Perlengkapan kasir POS |
| **SPL-014** | Bengkel Pendingin Teknik | Servis Cold Storage | Servis rutin kompresor chiller & kalibrasi suhu | Kwitansi Servis Mesin | Pemeliharaan aset outlet |
| **SPL-015** | Supplier Perisa Flavour | Perisa Halal Makanan | Sari cokelat Belanda, vanila, matcha bersertifikat | Sertifikat Halal Bahan | Formulasi rasa olahan |
| **SPL-016** | SPBU Sudirman Metro | Bahan Bakar Minyak | Bensin armada motor operasional kurir antar | Struk Pembelian SPBU | Kas kecil transportasi |
| **SPL-017** | Toko ATK & Kantor Metro | Alat Tulis Kantor | Buku arsip fisik, map nota, spidol, kertas HVS | Nota Belanja ATK | Administrasi laporan |
| **SPL-018** | Jasa Pengolah IPAL Biogas | Pemeliharaan IPAL | Perawatan bak instalasi limbah kotoran ternak | Kuitansi Jasa Kebersihan | Kebersihan area wisata |
| **SPL-019** | Toko Plastik Ramah Lingkungan| Kantong Belanja | Kantong belanja kresek *biodegradable* | Nota Grosir Kantong | Pembungkus belanjaan POS |
| **SPL-020** | PT Midtrans (Payment Gateway) | Gerbang Pembayaran | Validasi otomatis transaksi QRIS & e-Wallet | Webhook JSON Settlement | Update otomatis status lunas |

---

## 📸 DOKUMENTASI SISTEM & GALERI ANTARMUKA PENGGUNA

### 1. Diagram Alur Transaksi Penjualan (*Flowchart System*)
Diagram alur yang memetakan proses operasional mulai dari pemesanan menu kasir POS, pemilihan metode bayar (Tunai / QRIS / Transfer), verifikasi pembayaran, pencetakan struk belanja, hingga pemutakhiran stok dan laporan laba-rugi otomatis.

<p align="center">
  <img src="assets/screenshots/flowchart_transaksi_penjualan.svg" alt="Diagram Alur Transaksi Penjualan Telaga Rizqy 21" width="600">
  <br><em>Gambar 1. Diagram Alur Transaksi Penjualan dan Keuangan Berbasis Web</em>
</p>

---

### 2. Antarmuka Kasir Point of Sale (POS) & Transaksi
Antarmuka kasir yang dirancang responsif, intuitif, dan optimal untuk layar laptop/desktop guna mempercepat proses pelayanan konsumen.

| No | Tampilan Layar | Deskripsi Fungsionalitas |
|:---:|:---|:---|
| 1 | `docs/screenshots/Cuplikan layar 2026-11-27 045936.png` | **Dashboard Finansial:** Kartu ringkasan omzet, laba kotor, beban operasional, dan grafik transaksi harian. |
| 2 | `docs/screenshots/Cuplikan layar 2026-11-27 050017.png` | **Kasir POS Modern:** Grid katalog varian olahan susu kambing dengan keranjang belanja interaktif. |
| 3 | `docs/screenshots/Cuplikan layar 2026-11-27 050034.png` | **Opsi Pembayaran Cepat:** Modal pop-up pemilihan skema pembayaran (Tunai, Transfer, QRIS). |
| 4 | `docs/screenshots/Cuplikan layar 2026-11-27 050058.png` | **QRIS Dinamis Midtrans:** Tampilan barcode QRIS yang siap dipindai oleh dompet digital konsumen. |
| 5 | `docs/screenshots/Cuplikan layar 2026-11-27 050115.png` | **Struk Kasir Digital:** Format cetak bukti pembayaran thermal 58mm yang siap dicetak ke printer. |
| 6 | `docs/screenshots/Cuplikan layar 2026-11-27 050137.png` | **Riwayat Transaksi Penjualan:** Tabel log transaksi real-time dengan status pembayaran dan opsi cetak ulang. |
| 7 | `docs/screenshots/Cuplikan layar 2026-11-27 050154.png` | **Detail Rincian Transaksi:** Rincian kuantitas per item, subtotal, potongan harga, dan nama petugas kasir. |
| 8 | `docs/screenshots/Cuplikan layar 2026-11-27 050203.png` | **Pencatatan Beban Operasional:** Formulir pengeluaran kas kecil (pakan, es batu, kemasan, operasional). |
| 9 | `docs/screenshots/Cuplikan layar 2026-11-27 050216.png` | **Laporan Arus Kas Masuk & Keluar:** Rekapitulasi mutasi keuangan harian dan bulanan. |
| 10 | `docs/screenshots/Cuplikan layar 2026-11-27 050234.png` | **Laporan Laba Rugi Eksekutif:** Analisis selisih pemasukan kasir dikurangi beban pengeluaran outlet. |
| 11 | `docs/screenshots/Cuplikan layar 2026-11-27 050312.png` | **Katalog Master Produk:** Pengaturan nama produk, kategori, harga modal, harga jual, dan stok minimum. |
| 12 | `docs/screenshots/Cuplikan layar 2026-11-27 050325.png` | **Pemberitahuan Stok Menipis:** Indikator visual otomatis ketika sisa stok produk berada di bawah batas aman. |
| 13 | `docs/screenshots/Cuplikan layar 2026-11-27 050402.png` | **Manajemen Akun Kasir & User:** Pengaturan multi-role untuk hak akses Admin dan Operator Kasir POS. |
| 14 | `docs/screenshots/Cuplikan layar 2026-11-27 050414.png` | **Log Aktivitas Pengguna:** Audit trail pencatatan setiap login, penambahan transaksi, dan perubahan data. |
| 15 | `docs/screenshots/Cuplikan layar 2026-11-27 050706.png` | **Optimasi Viewport Laptop:** Tata letak antarmuka yang proporsional pada resolusi 1366x768 dan 1920x1080. |

---

## 🛠️ Panduan Instalasi dan Pengujian Lokal

Bagi penguji atau pengembang yang ingin menjalankan sistem di komputer lokal:

### 1. Kebutuhan Perangkat Lunak
* PHP versi 8.1 atau lebih baru (direkomendasikan via Laragon / XAMPP)
* Ekstensi PHP: `pdo_mysql`, `mbstring`, `openssl`, `curl`, `fileinfo`
* Basis Data: MariaDB / MySQL 8.0+
* Web Browser: Google Chrome / Microsoft Edge

### 2. Langkah Menjalankan Aplikasi
```bash
# 1. Masuk ke direktori aplikasi
cd "c:\Users\advan\Documents\Skripsi kating\laravel-app"

# 2. Pastikan file konfigurasi .env aktif
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=telagarizqy21_db
# DB_USERNAME=root
# DB_PASSWORD=

# 3. Jalankan migrasi dan seeder data
php artisan migrate --seed

# 4. Jalankan server lokal
php artisan serve --port=8000
```
Buka browser pada alamat `http://127.0.0.1:8000`. Gunakan akun demo berikut untuk pengujian:
* **Akun Administrator:** Username `admin` / Password `admin123`
* **Akun Kasir:** Username `kasir` / Password `kasir123`

---

<p align="center">
  <strong>© 2026 Telaga Rizqy 21 - M. Fahrul Rajab Firdaus (NPM 24430011)</strong><br>
  Fakultas Ilmu Komputer (FIKOM) - Universitas Muhammadiyah Metro
</p>
