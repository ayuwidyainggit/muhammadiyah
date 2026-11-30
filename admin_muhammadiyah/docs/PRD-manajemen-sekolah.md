# PRD: Manajemen Sekolah

## 1. Informasi Dokumen

| Atribut | Isi |
| --- | --- |
| Nama produk / fitur | Manajemen Sekolah |
| Klien / proyek | Admin Pusat Muhammadiyah -- Platform Invoicing & Payment SPP (GeekGarden) |
| Versi dokumen | v0.6 |
| Status | Draft |
| Penulis | Tim Produk GeekGarden |
| Product Owner | [Nama PO Klien] |
| Solution Architect | [Nama SA] |
| Tanggal dibuat | 25-10-2026 |
| Target rilis | [DD-MM-YYYY / Sprint X] |
| Dokumen terkait | `manajemen.html`, `app.js`, PRD Pendaftaran Sekolah, PRD Dashboard Konsolidasi |

### Riwayat Revisi

| Versi | Tanggal | Penulis | Perubahan |
| --- | --- | --- | --- |
| v0.1 | 25-10-2026 | Tim Produk GeekGarden | Draft awal berdasarkan prototipe `manajemen.html` (daftar sekolah, Info Sekolah, Rekening Penampung, Reminder & Template, nonaktifkan/aktifkan sekolah) |
| v0.2 | 02-11-2026 | Tim Produk GeekGarden | Sinkronisasi dengan prototipe terkini: (1) Rekening Penampung berubah dari form tunggal menjadi manajemen multi-rekening per sekolah (tambah/edit/hapus, filter, status verifikasi, rekening utama, minimal 1 rekening aktif); (2) channel Reminder & Template diperbarui dari WA/SMS/Email menjadi WA/Email/Push Notif/Notif Aplikasi; (3) tambah mode "Detail" (read-only) terpisah dari mode "Kelola" pada daftar sekolah; (4) tambah catatan bahwa wali murid tetap bisa login ke App Wali Murid untuk melunasi tunggakan lama meski sekolah sudah Nonaktif |
| v0.3 | 02-11-2026 | Tim Produk GeekGarden | Sinkronisasi dengan prototipe terkini: (1) field Struktur Organisasi dipecah menjadi 3 field terpisah -- Wilayah (PWM), Daerah (PDM), Cabang (PCM) -- baik di kolom tabel daftar sekolah maupun di tab Info Sekolah; (2) tambah field teks "Nama Bank Lainnya" pada form Rekening Penampung, muncul saat dropdown Nama Bank diisi "Lainnya"; (3) tambah toolbar pencarian & filter pada Daftar Sekolah (cari Nama Sekolah/NPSN, filter Wilayah (PWM), filter Status) |
| v0.4 | 03-11-2026 | Tim Produk GeekGarden | Perombakan navigasi & penyederhanaan lingkup berdasarkan prototipe terkini: (1) mode "Kelola" diubah dari 3 tab bebas menjadi **wizard 4 step** (Info Sekolah → Akun Awal → Rekening Penampung → Review) dengan tombol Lanjut/Kembali -- step tetap bisa diklik langsung kapan saja; (2) step baru **"Akun Awal"** ditambahkan, berisi kartu "Akun Awal -- Admin Sekolah" (Nama, Peran, No. WhatsApp, Email akun login) yang sebelumnya tidak ada sama sekali di halaman ini, plus kartu Kontak Sekolah yang dipindah dari tab Info Sekolah; (3) field Alamat Lengkap ditambahkan ke Info Sekolah, dan Wilayah (PWM)/Daerah (PDM)/Cabang (PCM) diubah dari readonly menjadi **dropdown cascading yang bisa diedit** (sebelumnya hanya bisa diisi saat Pendaftaran Sekolah); (4) step Review kini menampilkan ringkasan per bagian (Info Sekolah/Akun Awal/Rekening Penampung) masing-masing dengan tombol "Edit" untuk kembali ke step terkait, diakhiri tombol **"Simpan Perubahan"** yang benar-benar menuliskan perubahan ke data sekolah (sebelumnya field-field ini bisa diisi tapi tidak pernah tersimpan); (5) fitur **Reminder & Template override per sekolah dihapus seluruhnya** dari lingkup halaman ini (FR-07/FR-08 pada versi sebelumnya); (6) tombol hapus & aktifkan/nonaktifkan pada baris tabel Rekening Penampung dihapus -- aksi yang tersisa hanya edit (✎) dan "Jadikan Utama"; (7) tombol Nonaktifkan/Aktifkan ditambahkan langsung pada baris Daftar Sekolah, tidak perlu lagi membuka "Kelola" dulu. |
| v0.5 | 09-11-2026 | Tim Produk GeekGarden | Menambahkan **penegakan cakupan akses berjenjang** (Pusat/Wilayah/Daerah/Cabang) pada Daftar Sekolah, berdasarkan field `cakupan` per akun yang sudah ada di modul Pengguna: (1) filter Daftar Sekolah diperluas dari hanya Wilayah (PWM) menjadi 3 filter cascading -- Wilayah (PWM), Daerah (PDM), dan Cabang (PCM); (2) baris sekolah yang ditampilkan kini selalu dibatasi sesuai cakupan akun yang login -- akun cakupan **Pusat** dapat mengakses seluruh sekolah, sedangkan akun cakupan **Wilayah/Daerah/Cabang** hanya dapat mengakses sekolah pada Wilayah (PWM)/Daerah (PDM)/Cabang (PCM) sesuai cakupannya masing-masing, terlepas dari filter yang dipilih; (3) tambah kotak keterangan cakupan akses (dinamis sesuai akun yang login) di atas filter bar; (4) tambah modal "⛔ Tidak Dapat Mengakses" yang muncul & mengembalikan filter ke nilai sebelumnya saat akun memilih kombinasi filter Wilayah/Daerah/Cabang di luar cakupannya (misal akun bercakupan Cabang PCM A memilih filter Cabang PCM B) -- lihat FR-13 s.d. FR-16 dan 6.3 Cakupan Akses. |
| v0.6 | 09-11-2026 | Tim Produk GeekGarden | Mengganti mekanisme penegakan cakupan pada filter Daftar Sekolah: modal "⛔ Tidak Dapat Mengakses" (allow-lalu-tolak setelah dipilih) **dihapus/diganti** (US-12, FR-15 direvisi) dengan **penguncian langsung di dropdown** (autofill + disabled bertingkat sesuai cakupan akun yang login) -- memakai fungsi/komponen cascading-lock yang sama dengan Step 1 Pendaftaran Sekolah (FR-07 di PRD Pendaftaran Sekolah), supaya logikanya konsisten & tidak diimplementasikan dua kali: akun cakupan **Pusat** tetap bebas memilih ketiga dropdown filter; akun cakupan **Wilayah (PWM)** -- dropdown PWM autofill & disabled, dropdown PDM & PCM tetap aktif (cascading, otomatis terbatas ke bawah PWM yang terkunci); akun cakupan **Daerah (PDM)** -- dropdown PWM & PDM autofill & disabled, hanya dropdown PCM yang aktif; akun cakupan **Cabang (PCM)** -- ketiga dropdown autofill & disabled sepenuhnya. Dengan pendekatan ini, kombinasi filter di luar cakupan tidak pernah bisa dipilih sejak awal, sehingga modal peringatan tidak lagi diperlukan. |

---

## 2. Ringkasan & Latar Belakang

### 2.1 Ringkasan

Manajemen Sekolah memungkinkan Super Admin/Admin Wilayah melihat daftar seluruh sekolah terdaftar dan mengelola konfigurasi masing-masing: data info sekolah, akun awal (admin sekolah & kontak sekolah), rekening penampung fee, serta menonaktifkan/mengaktifkan kembali sekolah. Fitur ini adalah pusat kendali operasional sekolah pasca-onboarding, dan sengaja dirancang memakai alur wizard yang sama dengan Pendaftaran Sekolah supaya Admin tidak perlu mempelajari dua pola UI berbeda.

### 2.2 Problem Statement

**Admin Pusat/Wilayah** mengalami **kesulitan mengelola data spesifik tiap sekolah (info sekolah, akun awal, rekening, status operasional) secara terpisah dan konsisten** saat **jumlah sekolah bertambah dan tiap perubahan harus diminta manual ke tim backend**, yang menyebabkan **inkonsistensi data dan risiko kesalahan saat menonaktifkan sekolah yang masih punya tunggakan siswa**.

### 2.3 Kondisi Saat Ini (As-Is)

Perubahan data sekolah, akun awal, atau rekening dilakukan via permintaan manual ke tim backend; status aktif/nonaktif sekolah tidak punya kontrol terpusat sehingga risiko sekolah dinonaktifkan tanpa mempertimbangkan tunggakan siswa yang belum lunas.

### 2.4 Kondisi yang Diharapkan (To-Be)

Admin dapat membuka daftar sekolah, memilih satu sekolah, dan mengelola seluruh konfigurasinya lewat wizard 4 step (Info Sekolah → Akun Awal → Rekening Penampung → Review) dari satu halaman -- step bisa diisi dalam urutan apa pun (klik langsung ke step manapun, atau pakai tombol Lanjut/Kembali), diakhiri step Review yang merangkum seluruh data per bagian (dengan tombol "Edit" untuk kembali ke step terkait) sebelum ditekan "Simpan Perubahan". Proses nonaktifkan/aktifkan bisa dilakukan langsung dari baris Daftar Sekolah maupun dari dalam wizard, keduanya mewajibkan alasan dan menampilkan peringatan tunggakan bila ada.

### 2.5 Kenapa Sekarang?

Setelah sekolah mulai aktif bertransaksi, kebutuhan pengelolaan harian (ubah info sekolah/akun awal, ubah rekening, nonaktifkan sekolah yang merger/tutup) menjadi rutin dan harus bisa dilakukan mandiri oleh Admin Pusat/Wilayah tanpa menunggu tim teknis.

---

## 3. Tujuan & Metrik Keberhasilan

### 3.1 Tujuan Bisnis

1. Memberikan satu titik kendali bagi Admin untuk mengelola konfigurasi tiap sekolah (info, akun awal, rekening) tanpa melibatkan tim backend.
2. Mencegah sekolah dinonaktifkan tanpa disertai pencatatan alasan dan kesadaran akan tunggakan siswa yang belum lunas.
3. Menyediakan satu alur wizard yang konsisten antara Pendaftaran Sekolah dan Manajemen Sekolah (field, tahapan step, dan pola Review per bagian yang sama), supaya Admin tidak perlu belajar dua pola UI berbeda untuk tugas yang serupa.
4. Memastikan setiap akun hanya dapat melihat & memfilter sekolah sesuai cakupan organisasinya (Pusat/Wilayah/Daerah/Cabang), supaya data sekolah milik wilayah/daerah/cabang lain tidak terekspos ke akun yang tidak berwenang.

### 3.2 Non-Tujuan (Out of Goal)

- Tidak mendukung penghapusan (delete) data sekolah secara permanen -- hanya status Aktif/Nonaktif.
- Tidak mendukung bulk edit/nonaktifkan banyak sekolah sekaligus pada fase ini.
- Tidak menangani write-off tunggakan dari halaman ini (write-off tunduk pada proses terpisah dengan approval Kepala Sekolah).
- Tidak mengelola Aturan Reminder & Template Pesan per sekolah dari halaman ini pada fase ini -- fitur override yang pernah ada (lihat v0.1 -- v0.3) dihapus dari lingkup Manajemen Sekolah; bila dibutuhkan kembali, akan dirancang ulang sebagai modul/halaman terpisah.
- Tidak mendukung satu akun dengan lebih dari satu cakupan sekaligus (mis. merangkap dua Wilayah) -- satu akun hanya memiliki satu level & nilai cakupan tunggal, diatur lewat modul Pengguna (lihat 6.3 Cakupan Akses).
- Tidak menyediakan aksi dari halaman ini untuk mengubah cakupan akses akun manapun -- cakupan tetap diatur lewat modul Pengguna, bukan dari Manajemen Sekolah.

### 3.3 Metrik Keberhasilan (KPI)

| Metrik | Baseline saat ini | Target | Cara ukur | Waktu evaluasi |
| --- | --- | --- | --- | --- |
| Waktu rata-rata update konfigurasi sekolah (info sekolah/akun awal/rekening) | [ ] (manual, via tiket backend) | < 5 menit (self-service) | Timestamp submit form | 2 bulan setelah rilis |
| % proses nonaktivasi sekolah yang menyertakan alasan tercatat | 0% (belum ada fitur) | 100% | Audit log alasan nonaktivasi | 1 bulan setelah rilis |
| Jumlah kasus sekolah dinonaktifkan tanpa sadar ada tunggakan siswa | [ ] | 0 kasus | Insiden yang dilaporkan vs total nonaktivasi | 3 bulan setelah rilis |
| Jumlah kasus akun mengakses/memfilter data sekolah di luar cakupan organisasinya (Wilayah/Daerah/Cabang) | [ ] (belum ditegakkan sebelum v0.5) | 0 kasus | Audit log percobaan mengakses data di luar cakupan lewat request API/console (karena lewat UI dropdown yang terkunci sudah mustahil dipilih) vs insiden kebocoran data yang dilaporkan | 1 bulan setelah rilis |

---

## 4. Stakeholder & Persona Pengguna

### 4.1 Stakeholder (RACI)

| Nama / Peran | Organisasi | RACI | Kepentingan |
| --- | --- | --- | --- |
| Product Owner | Klien (Muhammadiyah Pusat) | A | Menyetujui alur nonaktivasi sekolah & perubahan data sekolah lewat wizard |
| Solution Architect | GeekGarden | R | Desain relasi data sekolah, akun awal, rekening |
| Tech Lead | GeekGarden | R | Implementasi tab & validasi form |
| QA Lead | GeekGarden | C | Strategi pengujian skenario tunggakan saat nonaktivasi |
| Admin Wilayah (PWM) | Klien | C/R | Pengguna utama yang mengelola sekolah di wilayahnya |
| Bendahara/Kepala Sekolah | Klien | I | Terdampak saat sekolah dinonaktifkan (tidak bisa login) |

### 4.2 Persona Pengguna

| Persona | Deskripsi | Tujuan utama | Pain point | Perangkat / kanal |
| --- | --- | --- | --- | --- |
| Super Admin Pusat | Mengelola seluruh sekolah nasional | Update konfigurasi sekolah cepat & aman | Tidak ada kontrol terpusat sebelumnya | Laptop/web |
| Admin Wilayah (PWM) | Mengelola sekolah di wilayahnya | Pastikan info sekolah, akun awal, dan rekening penampung selalu akurat tanpa menunggu tim backend | Perubahan data sekolah sebelumnya harus lewat tiket manual ke tim backend | Laptop/web |
| Staff Keuangan Pusat | Memantau status & rekening sekolah | Pastikan rekening fee benar sebelum pencairan | Data rekening tidak terverifikasi | Laptop/web |

---

## 5. Ruang Lingkup & User Stories

### 5.1 Ruang Lingkup

| In Scope (fase ini) | Out of Scope (fase berikutnya / tidak dikerjakan) |
| --- | --- |
| Daftar sekolah (nama, NPSN, Wilayah/PWM, Daerah/PDM, Cabang/PCM sebagai kolom terpisah, status rekening penampung, status) dengan dua mode akses: "Kelola" (wizard, edit) dan "Detail" (tab, read-only), dilengkapi pencarian (nama/NPSN), filter (Wilayah, Status), dan tombol cepat Nonaktifkan/Aktifkan langsung per baris | Bulk action (nonaktifkan/edit banyak sekolah sekaligus) |
| Step Info Sekolah (profil, status, Wilayah (PWM)/Daerah (PDM)/Cabang (PCM) sebagai 3 dropdown cascading yang bisa diedit, Alamat Lengkap, riwayat status) | Penghapusan permanen data sekolah |
| Step Akun Awal -- kartu Akun Awal (Admin Sekolah: Nama, Peran, No. WhatsApp, Email) dan kartu Kontak Sekolah (Email Sekolah, Nama Kontak Person, No. WhatsApp Kontak Person) | Multi-akun Admin per sekolah (saat ini hanya 1 akun Admin, sama seperti Pendaftaran Sekolah) |
| Step Rekening Penampung -- manajemen multi-rekening per sekolah (tambah/edit, cari & filter per bank/status, status verifikasi, tandai rekening utama; minimal 1 rekening) | Write-off tunggakan (proses terpisah); hapus & aktifkan/nonaktifkan rekening langsung dari tabel (dihapus dari UI versi ini) |
| Step Review -- ringkasan per bagian (Info Sekolah/Akun Awal/Rekening Penampung) dengan tombol "Edit" untuk kembali ke step terkait, diakhiri tombol "Simpan Perubahan" yang menuliskan perubahan ke data sekolah | Aturan Reminder & Template Pesan override per sekolah (dihapus dari lingkup Manajemen Sekolah, lihat 3.2) |
| Nonaktifkan Sekolah (dengan alasan wajib + peringatan tunggakan) & Aktifkan Kembali -- bisa dipicu dari baris Daftar Sekolah maupun dari kartu Aksi Sekolah di step Info Sekolah | Notifikasi otomatis ke wali murid saat sekolah dinonaktifkan |
| Filter Wilayah (PWM)/Daerah (PDM)/Cabang (PCM) cascading pada Daftar Sekolah, penegakan cakupan akses berjenjang sesuai akun yang login (Pusat = semua sekolah; Wilayah/Daerah/Cabang = sesuai cakupan akun), dengan dropdown filter yang otomatis terkunci (autofill + disabled bertingkat) sesuai cakupan -- memakai fungsi yang sama dengan FR-07 di PRD Pendaftaran Sekolah | Pengaturan/ubah cakupan akses akun dari halaman ini (tetap di modul Pengguna); dukungan satu akun dengan lebih dari satu cakupan |

### 5.2 Prioritas (MoSCoW)

- **Must have** -- Daftar sekolah (+ tombol cepat Nonaktifkan/Aktifkan), wizard step Info Sekolah & Akun Awal, Nonaktifkan/Aktifkan dengan validasi tunggakan, penegakan cakupan akses berjenjang (Pusat/Wilayah/Daerah/Cabang) pada Daftar Sekolah.
- **Should have** -- Step Rekening Penampung, step Review dengan Edit per bagian & Simpan Perubahan, mode Detail (read-only), pencarian & filter Daftar Sekolah (termasuk filter Daerah/Cabang & penguncian dropdown sesuai cakupan akun).
- **Could have** -- Riwayat status sekolah yang lebih detail (multi-entry, bukan hanya entri terakhir).
- **Won't have (now)** -- Bulk action, penghapusan permanen, write-off dari halaman ini, Aturan Reminder & Template override per sekolah (dihapus dari lingkup), hapus/aktifkan-nonaktifkan rekening langsung dari tabel, pengaturan cakupan akses dari halaman ini.

### 5.3 User Stories

| ID | User story | Prioritas | Acceptance criteria |
| --- | --- | --- | --- |
| US-01 | Sebagai Admin, saya ingin melihat daftar seluruh sekolah terdaftar beserta status dan rekening penampungnya, supaya saya bisa memilih sekolah yang perlu dikelola. | Must | Given saya membuka Manajemen Sekolah, When halaman dimuat, Then tabel menampilkan Nama Sekolah, NPSN, Wilayah (PWM), Daerah (PDM), Cabang (PCM), Rekening Penampung, Status, dan tombol "Kelola"/"Detail" untuk setiap sekolah |
| US-02 | Sebagai Admin, saya ingin mengubah data Info Sekolah (nama, NPSN, jenjang, Wilayah/Daerah/Cabang, alamat), supaya data sekolah tetap akurat. | Must | Given saya di step Info Sekolah, When saya mengubah field, lalu membuka step Review dan menekan "Simpan Perubahan", Then data tersimpan dan tercermin di judul halaman serta Daftar Sekolah; And selama saya belum menekan "Simpan Perubahan" di Review, perubahan belum tersimpan permanen |
| US-03 | Sebagai Admin, saya ingin mengelola satu atau lebih rekening penampung sekolah (tambah, edit, cari/filter, tandai rekening utama), supaya pencairan fee sekolah ini selalu mengarah ke rekening yang benar dan terverifikasi. | Must | Given saya di step Rekening Penampung, When saya menambah/mengubah data rekening (Nama Bank -- termasuk opsi "Lainnya", Nomor Rekening, Nama Pemilik) dan menekan "Simpan" pada panel rekening, Then sistem memvalidasi data (nomor rekening 6-20 digit, nama pemilik minimal 3 karakter, kombinasi bank+nomor tidak duplikat) dan menampilkan konfirmasi "Rekening Penampung berhasil disimpan"; And ketika saya menandai satu rekening sebagai "utama", rekening utama sebelumnya otomatis tidak lagi utama |
| US-04 | Sebagai Admin, saya ingin menonaktifkan sekolah yang sudah tidak beroperasi (misal merger), supaya staf sekolah tersebut tidak bisa login dan tidak ada tagihan baru diterbitkan. | Must | Given sekolah berstatus Aktif dan punya tunggakan siswa, When saya menekan "Nonaktifkan Sekolah", Then sistem menampilkan jumlah siswa & nominal tunggakan, mewajibkan saya mengisi alasan dan mencentang pernyataan paham tunggakan tetap harus ditagih, sebelum tombol konfirmasi aktif |
| US-05 | Sebagai Admin, saya ingin mengaktifkan kembali sekolah yang sebelumnya dinonaktifkan, supaya sekolah tersebut bisa beroperasi normal lagi. | Should | Given sekolah berstatus Nonaktif, When saya menekan "Aktifkan Kembali" dan konfirmasi, Then status sekolah berubah menjadi Aktif dan staf sekolah bisa login kembali |
| US-06 | Sebagai Admin, saya ingin melihat dan mengubah Akun Awal (Admin Sekolah) beserta Kontak Sekolah dalam satu step terpisah, supaya informasi akun login dan kontak administratif sekolah mudah ditinjau tanpa tercampur dengan data profil sekolah. | Must | Given saya di step Akun Awal, When halaman dibuka, Then saya melihat kartu "Akun Awal -- Admin Sekolah" (Nama, Peran = Admin [readonly], No. WhatsApp, Email) dan kartu "Kontak Sekolah" (Email Sekolah, Nama Kontak Person, No. WhatsApp Kontak Person); And perubahan pada kedua kartu tersimpan lewat "Simpan Perubahan" di step Review |
| US-07 | Sebagai Admin/Staff dengan hak akses lihat saja, saya ingin membuka detail sekolah dalam mode "Detail" (read-only), supaya saya bisa meninjau seluruh konfigurasi sekolah tanpa risiko mengubah data secara tidak sengaja. | Should | Given saya menekan tombol "Detail" pada daftar sekolah, When halaman detail terbuka, Then navigasi berubah dari stepper menjadi tab biasa tanpa step Review, seluruh field dinonaktifkan, dan tombol aksi (Nonaktifkan/Aktifkan, Tambah Rekening, Lanjut/Kembali, Simpan Perubahan) disembunyikan, dan badge "READ ONLY" ditampilkan di judul halaman |
| US-08 | Sebagai Admin, saya ingin mencari dan memfilter daftar sekolah berdasarkan nama/NPSN, Wilayah (PWM), dan Status, supaya saya cepat menemukan sekolah yang perlu dikelola saat jumlah sekolah terdaftar sudah banyak. | Should | Given saya mengetik kata kunci pada kotak cari atau memilih filter Wilayah (PWM)/Status, When input berubah, Then tabel daftar sekolah langsung memperbarui hasil tanpa reload halaman; And jika tidak ada sekolah yang cocok, tabel menampilkan pesan "Tidak ada sekolah yang cocok dengan filter." |
| US-09 | Sebagai Admin, saya ingin meninjau ringkasan seluruh perubahan per bagian (Info Sekolah/Akun Awal/Rekening Penampung) di step Review sebelum menyimpan, dan bisa langsung kembali ke bagian tertentu lewat tombol "Edit", supaya saya tidak perlu menebak-nebak bagian mana yang masih perlu diperbaiki. | Should | Given saya berada di step Review, When saya menekan "Edit" pada salah satu bagian, Then wizard langsung berpindah ke step terkait; And setelah saya mengubah data lalu kembali ke Review, ringkasan ter-update otomatis menampilkan nilai terbaru dari form |
| US-10 | Sebagai Admin, saya ingin menekan tombol Nonaktifkan/Aktifkan langsung dari baris Daftar Sekolah, supaya saya tidak perlu membuka "Kelola" dulu hanya untuk mengubah status operasional sekolah. | Should | Given saya di Daftar Sekolah, When saya menekan "Nonaktifkan" (untuk sekolah berstatus Aktif) atau "Aktifkan" (untuk sekolah berstatus Nonaktif) pada suatu baris, Then modal konfirmasi terkait terbuka langsung tanpa harus membuka halaman Kelola/Detail terlebih dahulu |
| US-11 | Sebagai Admin dengan cakupan Pusat, saya ingin bisa mengakses & memfilter seluruh sekolah di semua Wilayah (PWM)/Daerah (PDM)/Cabang (PCM), supaya saya bisa memantau seluruh sekolah secara nasional tanpa batasan. | Must | Given akun saya memiliki cakupan "Pusat", When saya membuka Manajemen Sekolah, Then ketiga dropdown filter (Wilayah/Daerah/Cabang) selalu dalam keadaan aktif (tidak pernah disabled/autofill) dan saya bisa memilih kombinasi filter apa pun, dengan seluruh sekolah pada kombinasi tersebut tetap tampil |
| US-12 | Sebagai Admin dengan cakupan Wilayah/Daerah/Cabang, saya ingin dropdown filter Wilayah/Daerah/Cabang otomatis terisi & terkunci (disabled) sesuai cakupan saya sendiri, supaya saya tidak bisa (sengaja atau tidak sengaja) memfilter ke wilayah organisasi lain yang bukan tanggung jawab saya -- tanpa perlu dulu salah pilih dan baru diperingatkan lewat modal. | Must | Given akun saya memiliki cakupan Cabang (misal PCM Wonokromo), When saya membuka Daftar Sekolah, Then dropdown Wilayah (PWM) terisi "PWM Jawa Timur" dan disabled, dropdown Daerah (PDM) terisi "PDM Surabaya" dan disabled, dropdown Cabang (PCM) terisi "PCM Wonokromo" dan disabled -- ketiganya tidak bisa diubah ke nilai lain sama sekali lewat dropdown ini |

---

## 6. Kebutuhan Fungsional

| ID | Modul | Deskripsi requirement | User story | Prioritas | Catatan / aturan bisnis |
| --- | --- | --- | --- | --- | --- |
| FR-01 | Daftar Sekolah | Sistem harus menampilkan tabel seluruh sekolah dengan kolom Nama Sekolah, NPSN, Wilayah (PWM), Daerah (PDM), Cabang (PCM), Rekening Penampung (status koneksi), Status, dan aksi per baris: "Kelola" (wizard edit), "Detail" (mode read-only), dan tombol cepat "Nonaktifkan"/"Aktifkan" sesuai status sekolah saat itu | US-01, US-10 | Must | Status ditampilkan dengan badge warna (Aktif/Nonaktif/Draft). Wilayah, Daerah, dan Cabang ditampilkan sebagai kolom terpisah, bukan satu string gabungan. Tombol Nonaktifkan hanya tampil untuk status Aktif, tombol Aktifkan hanya untuk status Nonaktif; keduanya membuka modal konfirmasi yang sama seperti di FR-04/FR-05 tanpa perlu membuka Kelola/Detail |
| FR-02 | Info Sekolah | Sistem harus menyediakan step "Info Sekolah" berisi form edit Nama Sekolah, NPSN, Jenjang, Status (readonly), Wilayah (PWM)/Daerah (PDM)/Cabang (PCM) sebagai 3 dropdown cascading, Alamat Lengkap, dan riwayat status jika pernah dinonaktifkan | US-02 | Must | Wilayah/Daerah/Cabang kini **bisa diedit langsung** dari step ini lewat 3 dropdown cascading (Daerah mengikuti pilihan Wilayah, Cabang mengikuti pilihan Daerah) -- sama seperti pola di Pendaftaran Sekolah, berbeda dari versi sebelumnya yang readonly. Perubahan pada seluruh field di step ini baru benar-benar tersimpan setelah menekan "Simpan Perubahan" di step Review (lihat FR-12) |
| FR-03 | Rekening Penampung | Sistem harus menyediakan manajemen rekening penampung per sekolah: tabel daftar rekening (Bank, No. Rekening, Nama Pemilik, Status Verifikasi), pencarian & filter (bank, status), tambah/edit rekening (Nama Bank -- dropdown dengan opsi "Lainnya" yang menampilkan field teks "Nama Bank Lainnya" bila dipilih, Nomor Rekening, Nama Pemilik, toggle "Jadikan rekening utama"), dan "Jadikan Utama" untuk rekening non-utama | US-03 | Must | Boleh lebih dari 1 rekening per sekolah, minimal harus ada 1 rekening. Nomor rekening wajib numerik 6-20 digit; Nama Pemilik minimal 3 karakter; kombinasi Bank+Nomor Rekening tidak boleh duplikat. Jika Nama Bank dipilih "Lainnya", field "Nama Bank Lainnya" wajib diisi minimal 3 karakter dan nilai tersebut yang disimpan sebagai Nama Bank (bukan literal "Lainnya"); pada mode edit, dropdown otomatis terpilih "Lainnya" dan field ini terisi ulang bila Nama Bank tersimpan di luar daftar tetap. **Pada versi ini, aksi hapus dan aktifkan/nonaktifkan rekening dihilangkan dari tampilan** -- hanya edit (✎) dan "Jadikan Utama" yang tersedia dari UI. Data ini hanya bersifat informasi (bukan proses otomatis) -- disbursement tetap dilakukan manual oleh admin Muhammadiyah, dan ini bukan rekening penampung SPP wali murid (terpusat) |
| FR-04 | Nonaktifkan Sekolah | Sistem harus menampilkan modal konfirmasi berisi jumlah siswa & nominal tunggakan (jika ada), field Alasan Nonaktivasi (wajib), dan checkbox pernyataan paham tunggakan tetap harus ditagih (wajib jika ada tunggakan) sebelum tombol konfirmasi bisa ditekan | US-04 | Must | Tombol konfirmasi disabled sampai alasan diisi dan (jika ada tunggakan) checkbox dicentang. Setelah dinonaktifkan: staf sekolah (Admin/Kepala Sekolah/Bendahara) tidak bisa lagi login ke Portal Sekolah dan tidak ada tagihan baru diterbitkan; namun wali murid yang masih punya tunggakan tetap bisa login ke App Wali Murid khusus untuk melihat & melunasi tagihan lama, dan dana yang masuk tetap diproses lewat mekanisme Host-to-Host seperti biasa |
| FR-05 | Aktifkan Kembali | Sistem harus menyediakan modal konfirmasi sederhana untuk mengubah status sekolah Nonaktif menjadi Aktif | US-05 | Should | Setelah aktif, staf sekolah bisa login dan tagihan baru mulai diterbitkan sesuai jadwal normal |
| FR-06 | Riwayat Status | Sistem harus menyimpan dan menampilkan riwayat nonaktivasi terakhir (tanggal, pelaku, alasan) di tab Info Sekolah | US-04 | Should | Format: "Dinonaktifkan [tanggal] oleh [nama] ([role]) -- Alasan: [teks]" |
| FR-09 | Mode Detail (Read-Only) | Sistem harus menyediakan mode "Detail" yang membuka halaman detail sekolah yang sama seperti mode "Kelola", namun navigasinya berubah dari stepper (wizard) menjadi tab biasa tanpa step Review, seluruh field dinonaktifkan, dan seluruh tombol aksi (Nonaktifkan/Aktifkan, Tambah Rekening, Lanjut/Kembali, Simpan Perubahan) disembunyikan, ditandai badge "READ ONLY" pada judul halaman | US-07 | Should | Tidak ada perubahan data yang mungkin terjadi dalam mode ini; ditujukan untuk peran dengan hak akses lihat saja. Step tetap bisa diklik langsung (navigasi tab), hanya saja tanpa opsi Lanjut/Kembali/Simpan Perubahan dan tanpa step Review |
| FR-10 | Pencarian & Filter Daftar Sekolah | Sistem harus menyediakan kotak pencarian (Nama Sekolah/NPSN) dan dropdown filter Wilayah (PWM) serta Status pada Daftar Sekolah, yang langsung memperbarui tabel saat diubah tanpa reload halaman | US-08 | Should | Opsi dropdown filter Wilayah (PWM) diisi otomatis dari daftar sekolah yang ada (bukan daftar tetap/hardcode); bila tidak ada hasil, tabel menampilkan pesan "Tidak ada sekolah yang cocok dengan filter." |
| FR-11 | Akun Awal | Sistem harus menyediakan step "Akun Awal" berisi kartu "Akun Awal -- Admin Sekolah" (Nama, Peran = Admin [readonly], No. WhatsApp, Email) dan kartu "Kontak Sekolah" (Email Sekolah, Nama Kontak Person, No. WhatsApp Kontak Person) | US-06 | Must | Kartu Akun Awal -- Admin Sekolah baru ditambahkan di versi ini (v0.4); sebelumnya hanya kartu Kontak Sekolah yang ada, tergabung keliru di bawah judul "Akun Awal". Peran selalu "Admin" dan tidak bisa diubah (segregation of duties, sama seperti Pendaftaran Sekolah) |
| FR-12 | Wizard & Review per Step | Sistem harus menyediakan navigasi wizard 4 step (Info Sekolah, Akun Awal, Rekening Penampung, Review) pada mode "Kelola", dengan step yang bisa diklik langsung maupun lewat tombol "Lanjut"/"Kembali"; step terakhir (Review) menampilkan ringkasan tiap bagian dengan tombol "Edit" untuk kembali ke step terkait, diakhiri tombol "Simpan Perubahan" | US-02, US-06, US-09 | Must | "Simpan Perubahan" menuliskan nilai Nama Sekolah, NPSN, Jenjang, Wilayah/Daerah/Cabang, Alamat, Akun Awal (Admin), dan Kontak Sekolah ke data sekolah, lalu memperbarui judul halaman dan Daftar Sekolah serta menampilkan toast konfirmasi. Sebelum versi ini, field-field tersebut bisa diedit di form namun tidak pernah benar-benar tersimpan. Tombol "Kembali" nonaktif di step pertama; label tombol "Lanjut" berubah jadi "Simpan Perubahan ✓" di step terakhir |
| FR-13 | Filter Daerah (PDM) & Cabang (PCM) | Sistem harus menambahkan dropdown filter Daerah (PDM) dan Cabang (PCM) pada Daftar Sekolah, cascading mengikuti pilihan Wilayah (PWM): Daerah hanya terisi & aktif setelah Wilayah dipilih, Cabang hanya terisi & aktif setelah Daerah dipilih | US-08 | Should | Opsi dropdown mengikuti struktur organisasi lengkap platform (bukan hanya sekolah yang sudah terdaftar), sama seperti dropdown cascading pada step Info Sekolah; mengganti/melengkapi filter Wilayah (PWM) tunggal dari FR-10 |
| FR-14 | Penegakan Cakupan Akses pada Daftar Sekolah | Baris sekolah yang ditampilkan di Daftar Sekolah harus selalu dibatasi sesuai cakupan akses akun yang login (lihat field `cakupan` pada data pengguna), terlepas dari nilai filter Wilayah/Daerah/Cabang yang sedang dipilih | US-11, US-12 | Must | Akun cakupan **Pusat** melihat seluruh sekolah; akun cakupan **Wilayah** hanya melihat sekolah pada Wilayah (PWM) sesuai cakupannya; akun cakupan **Daerah** hanya melihat sekolah pada Wilayah+Daerah (PWM+PDM) sesuai cakupannya; akun cakupan **Cabang** hanya melihat sekolah pada Wilayah+Daerah+Cabang (PWM+PDM+PCM) sesuai cakupannya -- lihat 6.3 Cakupan Akses |
| FR-15 | Dropdown Filter Terkunci Sesuai Cakupan | Dropdown filter Wilayah (PWM), Daerah (PDM), dan Cabang (PCM) pada Daftar Sekolah harus otomatis terisi dan dinonaktifkan (disabled) secara bertingkat sesuai Cakupan akun yang login, memakai fungsi/komponen cascading-lock yang sama dengan Step 1 Pendaftaran Sekolah (FR-07 di PRD Pendaftaran Sekolah) | US-12 | Must | Aturan sama persis dengan FR-07: **Cakupan Pusat** -- ketiga dropdown filter tetap aktif & bebas dipilih (cascading biasa, tidak ada yang terkunci); **Cakupan Wilayah (PWM)** -- dropdown PWM autofill & disabled sesuai PWM akun yang login, dropdown PDM & PCM tetap aktif (opsinya otomatis terbatas hanya yang berada di bawah PWM yang terkunci); **Cakupan Daerah (PDM)** -- dropdown PWM & PDM autofill & disabled, hanya dropdown PCM yang aktif (opsinya terbatas hanya yang di bawah PDM tersebut); **Cakupan Cabang (PCM)** -- ketiga dropdown (PWM, PDM, PCM) autofill & disabled, tidak ada yang bisa diubah. Karena kombinasi di luar cakupan tidak pernah bisa dipilih sejak awal, modal peringatan "⛔ Tidak Dapat Mengakses" dari versi sebelumnya (v0.5) **dihapus dari lingkup** -- tidak dibutuhkan lagi |
| FR-16 | Keterangan Cakupan Akses | Sistem harus menampilkan kotak informasi di atas filter bar Daftar Sekolah yang menjelaskan cakupan akses akun yang sedang login secara dinamis | US-11, US-12 | Should | Teks menyesuaikan level cakupan: Pusat ("dapat mengakses & memfilter seluruh sekolah..."), atau Wilayah/Daerah/Cabang (menyebutkan nilai cakupan spesifik akun & menjelaskan mengapa sebagian/seluruh dropdown filter di atasnya sudah terisi & dinonaktifkan secara otomatis -- lihat FR-15) |

### 6.1 Hak Akses per Peran

| Fitur | Super Admin | Admin Wilayah | Staff Keuangan Pusat | Viewer |
| --- | --- | --- | --- | --- |
| Lihat daftar sekolah | Read | Read | Read | -- |
| Buka mode "Detail" (read-only, seluruh tab) | Read | Read | Read | -- |
| Edit Info Sekolah | CRUD | CRUD | -- | -- |
| Edit Rekening Penampung | CRUD | CRUD | -- | -- |
| Nonaktifkan/Aktifkan sekolah | Ya | Ya | -- | -- |
| Edit Akun Awal (Admin Sekolah & Kontak Sekolah) | CRUD | CRUD | -- | -- |

*Catatan: tabel di atas mengatur hak akses **jenis aksi** (Read/CRUD) berdasarkan peran. Sekolah **mana saja** yang boleh dilihat/diaksi tetap dibatasi lebih lanjut oleh cakupan organisasi (Pusat/Wilayah/Daerah/Cabang) pada akun tersebut, terlepas dari perannya -- lihat 6.3 Cakupan Akses. Kedua dimensi ini berlaku bersamaan: peran menentukan boleh tidaknya suatu aksi, cakupan menentukan pada sekolah mana saja aksi itu boleh dilakukan.*

### 6.2 Notifikasi

| Pemicu | Penerima | Kanal | Isi singkat |
| --- | --- | --- | --- |
| Sekolah dinonaktifkan | Staf sekolah (Admin/Kepsek/Bendahara) | Email/WhatsApp (disarankan) | Status sekolah berubah menjadi Nonaktif |
| Sekolah diaktifkan kembali | Staf sekolah | Email/WhatsApp (disarankan) | Status sekolah berubah menjadi Aktif, bisa login kembali |
| Rekening penampung diubah | Staff Keuangan Pusat (disarankan) | Internal/audit log | Perubahan rekening fee sekolah X |

### 6.3 Cakupan Akses (PWM/PDM/PCM)

Setiap akun memiliki field `cakupan` yang diatur lewat modul Pengguna (di luar lingkup halaman ini), terdiri dari level `Pusat`, `Wilayah`, `Daerah`, atau `Cabang`. Level ini menentukan sekolah mana saja yang bisa dilihat & difilter pada Daftar Sekolah di halaman Manajemen Sekolah.

| Cakupan Akun | Sekolah yang bisa diakses & difilter |
| --- | --- |
| Pusat | Seluruh sekolah, di semua Wilayah (PWM), Daerah (PDM), dan Cabang (PCM) -- tanpa batasan |
| Wilayah | Hanya sekolah pada 1 Wilayah (PWM) sesuai field cakupan akun; seluruh Daerah (PDM) & Cabang (PCM) di bawah Wilayah tersebut ikut terjangkau |
| Daerah | Hanya sekolah pada 1 Wilayah (PWM) + 1 Daerah (PDM) sesuai field cakupan akun; seluruh Cabang (PCM) di bawah Daerah tersebut ikut terjangkau |
| Cabang | Hanya sekolah pada 1 Wilayah (PWM) + 1 Daerah (PDM) + 1 Cabang (PCM) spesifik sesuai field cakupan akun -- paling sempit |

Dropdown filter Wilayah/Daerah/Cabang pada Daftar Sekolah otomatis disesuaikan dengan cakupan ini: field yang sudah pasti (misal Wilayah & Daerah untuk akun bercakupan Daerah) langsung terisi & dinonaktifkan (disabled) sejak halaman dibuka, sehingga akun tidak pernah bisa memilih nilai di luar cakupannya sendiri lewat dropdown ini -- lihat FR-14 & FR-15 (memakai fungsi cascading-lock yang sama dengan FR-07 di PRD Pendaftaran Sekolah). Akun bercakupan Pusat tidak dibatasi sama sekali; seluruh dropdown filter tetap aktif.

---

## 7. Kebutuhan Non-Fungsional

| ID | Kategori | Requirement | Target terukur |
| --- | --- | --- | --- |
| NFR-01 | Performa | Waktu muat daftar sekolah | p95 < 1,5 detik untuk ≤ 5.000 sekolah (dengan paginasi/lazy-load) |
| NFR-02 | Validasi | Tombol konfirmasi nonaktivasi tidak aktif sebelum alasan & checklist terpenuhi | 100% enforced di client & server |
| NFR-03 | Konsistensi | Status sekolah di daftar dan di detail selalu sinkron setelah aksi aktifkan/nonaktifkan | 0% selisih status antar tampilan dalam satu sesi |
| NFR-04 | Auditability | Setiap nonaktivasi tercatat waktu, pelaku, dan alasan | 100% tercatat, dapat ditelusuri |
| NFR-05 | Konsistensi | Perubahan yang ditekan lewat "Simpan Perubahan" di step Review harus menuliskan seluruh field dari step Info Sekolah & Akun Awal secara bersamaan (atomic), tidak ada field yang tersimpan sebagian | 100% field tersimpan dalam satu aksi "Simpan Perubahan", 0% penyimpanan sebagian |
| NFR-06 | Usability | Admin dapat menyelesaikan 1 siklus edit konfigurasi (buka sekolah → ubah → simpan) tanpa panduan | < 3 menit |
| NFR-07 | Keamanan cakupan data | Baris Daftar Sekolah yang ditampilkan tidak boleh pernah melebihi cakupan akses akun yang login, terlepas dari filter yang dipilih di UI | 100% enforced; pada fase prototipe ini validasi baru di sisi client, wajib diterapkan ulang di level API/backend sebelum go-live produksi (lihat 11. Pertanyaan Terbuka & 12. Risiko) |

---

## 8. Alur Pengguna & Desain

- Alur utama: Menu "Manajemen Sekolah" → Daftar Sekolah → klik "Kelola" → wizard 4 step (Info Sekolah → Akun Awal → Rekening Penampung → Review) → tekan "Simpan Perubahan" di step Review; atau → klik "Nonaktifkan"/"Aktifkan" langsung dari baris Daftar Sekolah maupun dari kartu "Aksi Sekolah" di step Info Sekolah, keduanya via modal konfirmasi yang sama.
- Wireframe: mengikuti struktur `manajemen.html` -- list panel & detail panel dengan **stepper** (bernomor, bisa diklik langsung + tombol Lanjut/Kembali) pada mode "Kelola", dan **tab biasa tanpa step Review** pada mode "Detail".
- Alur cakupan akses: Admin login → kotak keterangan cakupan tampil di atas filter bar (menyesuaikan cakupan akun) → dropdown filter Wilayah/Daerah/Cabang yang sudah pasti sesuai cakupan otomatis terisi & disabled sejak halaman dibuka → Daftar Sekolah otomatis hanya menampilkan sekolah dalam cakupan → Admin hanya bisa memilih dropdown yang masih aktif (jika ada, misal PCM untuk akun bercakupan Daerah) → tabel memperbarui hasil sesuai pilihan, selalu dalam batas cakupannya.
- Edge case yang wajib ditangani: sekolah berstatus Draft (aksi nonaktifkan/aktifkan tidak relevan dan disembunyikan), sekolah dengan tunggakan nol (modal nonaktivasi menampilkan pesan "tidak ada tunggakan" tanpa checklist tambahan), sekolah dinonaktifkan lalu diaktifkan berkali-kali (riwayat status terbaru menimpa yang lama pada fase ini), memilih "Lainnya" pada Nama Bank tanpa mengisi field "Nama Bank Lainnya" (sistem menolak simpan), pencarian/filter Daftar Sekolah yang tidak menemukan hasil (tabel menampilkan pesan kosong, bukan tabel blank), sekolah Nonaktif dengan tunggakan tersisa (wali murid tetap bisa login ke App Wali Murid untuk melunasi tagihan lama meski staf sekolah sudah tidak bisa login), Admin mengubah data di beberapa step lalu menutup halaman *tanpa* menekan "Simpan Perubahan" di Review (perubahan tidak tersimpan -- lihat Risiko bagian 12), dan akun bercakupan Wilayah/Daerah/Cabang yang membuka Daftar Sekolah mendapati sebagian/seluruh dropdown filter Wilayah/Daerah/Cabang sudah terisi & disabled sejak awal (tidak ada aksi "ditolak" -- opsi di luar cakupan memang tidak pernah bisa dipilih, Daftar Sekolah juga tidak pernah kosong tiba-tiba karenanya).

---

## 9. Integrasi & Dependensi

| Sistem eksternal | Fungsi | Metode | PIC | Status |
| --- | --- | --- | --- | --- |
| Modul Pendaftaran Sekolah | Sumber data awal sekolah (profil, struktur organisasi, rekening awal) | Internal (shared data store) | [ ] | [ ] |
| Modul RBAC & Pengguna | Validasi siapa yang bisa login setelah status sekolah berubah | Internal API | [ ] | [ ] |

---

## 10. Kebutuhan Data

- Entitas utama: Sekolah (atribut termasuk nama, NPSN, jenjang, status, **wilayah/PWM, daerah/PDM, cabang/PCM sebagai 3 field terpisah** yang bisa diedit, alamat lengkap, akun awal admin [nama, no. WhatsApp, email, peran="Admin"], kontak sekolah [email, nama kontak person, no. WhatsApp]), RekeningPenampungSekolah (relasi satu-ke-banyak terhadap Sekolah; atribut: bank -- termasuk nama bank kustom hasil input "Nama Bank Lainnya", nomor rekening, nama pemilik, status verifikasi, flag utama), RiwayatStatusSekolah, Tunggakan (agregat per sekolah).
- Entitas AturanReminderSekolah dan TemplatePesanSekolah (override per sekolah) **dihapus dari lingkup data halaman ini sejak v0.4** -- lihat 3.2 Non-Tujuan.
- Entitas Pengguna memiliki field `cakupan` (level: Pusat/Wilayah/Daerah/Cabang, serta nilai `pwm`/`pdm`/`pcm` sesuai level) yang menentukan subset Sekolah yang boleh diakses & difilter akun tersebut pada halaman ini -- lihat 6.3 Cakupan Akses. Field ini dikelola dari modul Pengguna, bukan dari Manajemen Sekolah.
- Retensi data: riwayat status sekolah & alasan nonaktivasi disimpan permanen untuk audit.
- Laporan yang dibutuhkan: daftar sekolah per status, daftar sekolah dengan tunggakan saat nonaktivasi.

---

## 11. Asumsi, Batasan & Pertanyaan Terbuka

**Asumsi:**

- Data tunggakan siswa per sekolah sudah tersedia secara real-time dari modul transaksi/invoicing saat modal nonaktivasi dibuka.
- Satu sekolah hanya memiliki satu akun Admin Sekolah yang dikelola dari step Akun Awal, sama seperti satu akun Admin yang dibuat saat Pendaftaran Sekolah.

**Batasan:**

- Nonaktivasi sekolah tidak menghapus/write-off tunggakan secara otomatis; write-off tetap memerlukan proses & approval tersendiri.

**Pertanyaan terbuka:**

| No | Pertanyaan | Ditujukan ke | Batas jawab | Jawaban |
| --- | --- | --- | --- | --- |
| 1 | Apakah riwayat status perlu menyimpan seluruh histori (multi-entry), bukan hanya entri terakhir? | PO klien | [DD-MM-YYYY] | [ ] |
| 2 | Apakah perlu notifikasi otomatis ke wali murid saat sekolah dinonaktifkan? | PO klien | [DD-MM-YYYY] | [ ] |
| 3 | Penegakan cakupan akses (6.3) pada fase ini baru divalidasi di sisi client (prototipe) -- apakah validasi yang identik di level API/backend menjadi prasyarat wajib sebelum go-live produksi, atau cukup diperkuat pada iterasi berikutnya? | PO klien / Tech Lead | [DD-MM-YYYY] | [ ] |
| 4 | Apakah suatu akun perlu mendukung lebih dari satu cakupan sekaligus (mis. merangkap 2 Wilayah berdekatan), atau cakupan tunggal per akun (seperti saat ini) sudah cukup untuk seluruh struktur organisasi Muhammadiyah? | PO klien | [DD-MM-YYYY] | [ ] |

---

## 12. Risiko & Mitigasi

| Risiko | Dampak (H/M/L) | Kemungkinan (H/M/L) | Mitigasi | PIC |
| --- | --- | --- | --- | --- |
| Sekolah dinonaktifkan tanpa Admin sadar ada tunggakan besar | H | M | Modal nonaktivasi wajib menampilkan jumlah & nominal tunggakan beserta checklist pemahaman | [ ] |
| Admin mengubah data di beberapa step lalu menutup halaman tanpa menekan "Simpan Perubahan" di Review, mengira perubahan sudah tersimpan | M | M | Label tombol terakhir dibuat jelas ("Simpan Perubahan ✓"); pertimbangkan dialog konfirmasi saat keluar bila ada perubahan belum disimpan (future improvement) | [ ] |
| Penegakan cakupan akses (Pusat/Wilayah/Daerah/Cabang) saat ini hanya divalidasi di sisi client (prototipe) -- bisa dilewati bila data/API diakses langsung tanpa melalui UI ini | H | M | Terapkan validasi cakupan yang identik (berdasarkan field `cakupan` pengguna) di level API/backend sebelum go-live produksi -- jangan hanya mengandalkan dropdown yang disabled di sisi client, karena atribut `disabled` HTML bisa dilewati lewat devtools/request langsung | [ ] |
| Admin dengan cakupan terbatas mengira dropdown filter yang disabled/autofill adalah bug atau sistem tidak responsif, bukan memahaminya sebagai batasan cakupan yang disengaja | L | M | Pastikan field yang disabled tetap menampilkan nilai cakupannya dengan jelas (bukan kosong/samar), dan kotak keterangan cakupan (FR-16) menjelaskan secara eksplisit mengapa field tersebut terkunci -- lihat FR-15/FR-16 | [ ] |

---

## 13. Rencana Rilis & Milestone

| Milestone | Deliverable | Target tanggal | Kriteria selesai |
| --- | --- | --- | --- |
| PRD approved | Dokumen ini v1.0 | [ ] | Ditandatangani PO |
| Desain selesai | Mockup tab & modal konfirmasi | [ ] | Review SA & klien |
| Development | Daftar + wizard 4 step (Info Sekolah/Akun Awal/Rekening Penampung/Review) + nonaktif/aktifkan | [ ] | Lolos code review |
| UAT | Build staging | [ ] | 0 bug critical, sign-off UAT |
| Go-live | Production | [ ] | Monitoring 2 minggu stabil |

---

## 14. Glosarium

| Istilah | Arti |
| --- | --- |
| Rekening Penampung | Rekening sekolah untuk pencairan bagi hasil fee, berbeda dari rekening penampung pusat SPP |
| Write-off | Penghapusan piutang/tunggakan dengan approval, biasanya untuk siswa pindah sekolah |
| Wizard | Alur pengisian form bertahap dalam beberapa step berurutan, diakhiri step Review sebelum data disimpan -- dipakai pada mode "Kelola" Manajemen Sekolah, sama seperti Pendaftaran Sekolah |
| Rekening Utama | Satu rekening penampung yang ditandai sebagai tujuan pencairan dana aktif untuk sekolah tersebut; menandai rekening lain sebagai utama otomatis menggantikan status utama sebelumnya |
| Push Notif | Notifikasi singkat yang tampil di perangkat wali murid (mis. lock screen), teksnya harus ringkas |
| Notif Aplikasi | Notifikasi yang tampil di halaman Notifikasi pada App Wali Murid, tidak terikat batas panjang pesan seperti Push Notif |
| Mode Detail | Tampilan halaman detail sekolah dalam keadaan read-only (semua field & tombol aksi dinonaktifkan/disembunyikan), berbeda dari mode "Kelola" yang memungkinkan edit penuh |
| PWM | Pimpinan Wilayah Muhammadiyah -- tingkat struktur organisasi setingkat provinsi, field "Wilayah" pada data sekolah |
| PDM | Pimpinan Daerah Muhammadiyah -- tingkat struktur organisasi setingkat kota/kabupaten, field "Daerah" pada data sekolah |
| PCM | Pimpinan Cabang Muhammadiyah -- tingkat struktur organisasi setingkat kecamatan, field "Cabang" pada data sekolah |
| Cakupan Akses | Batas organisasi (Pusat/Wilayah/Daerah/Cabang) yang menentukan sekolah mana saja yang bisa diakses & difilter oleh suatu akun, ditentukan oleh field `cakupan` pada data pengguna (lihat 6.3 Cakupan Akses) |

---

## 15. Persetujuan

| Peran | Nama | Tanda tangan | Tanggal |
| --- | --- | --- | --- |
| Product Owner (klien) | [ ] | [ ] | [ ] |
| Project Manager | [ ] | [ ] | [ ] |
| Solution Architect | [ ] | [ ] | [ ] |
| Tech Lead | [ ] | [ ] | [ ] |

---

### Checklist Kualitas PRD

- [x] Problem statement didukung konteks penggunaan (perlu divalidasi dengan data riil klien)
- [x] Setiap tujuan punya KPI dengan baseline dan target
- [x] Out of scope ditulis eksplisit
- [x] Setiap user story punya acceptance criteria Given-When-Then
- [x] NFR ditulis dengan angka terukur
- [ ] Semua integrasi punya PIC dan status (menunggu konfirmasi PIC)
- [ ] Pertanyaan terbuka punya batas waktu jawab (menunggu tanggal dari PO)
- [x] PRD tidak membahas detail teknis implementasi
