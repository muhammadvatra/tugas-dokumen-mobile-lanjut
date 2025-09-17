# SRS - Spesifikasi Kebutuhan Perangkat Lunak (MVP)

## 1. Pendahuluan
### 1.1 Tujuan
Dokumen SRS ini mendeskripsikan kebutuhan fungsional dan non-fungsional untuk aplikasi pencatatan tugas mobile (MVP) dengan pengingat alarm.

### 1.2 Ruang Lingkup
Aplikasi akan berjalan di perangkat Android & iOS, menyimpan data secara lokal (SQLite) dan menyediakan notifikasi lokal pada waktu yang ditentukan per tugas.

## 2. Kebutuhan Fungsional
### 2.1 Autentikasi (opsional MVP)
- RF-1: Pengguna bisa menggunakan mode guest tanpa login.
- RF-2: Pilihan registrasi/login via email (opsional untuk MVP).

### 2.2 Manajemen Tugas
- RF-3: Pengguna bisa membuat tugas dengan minimal judul dan waktu alarm (opsional).
- RF-4: Pengguna bisa mengedit semua atribut tugas.
- RF-5: Pengguna bisa menghapus tugas.
- RF-6: Pengguna bisa menandai tugas sebagai selesai.

### 2.3 Alarm & Notifikasi
- RF-7: Pengguna bisa mengatur waktu alarm untuk setiap tugas.
- RF-8: Aplikasi menampilkan notifikasi lokal pada waktu alarm walau aplikasi ditutup.
- RF-9: Notifikasi memiliki aksi: Selesai (menandai tugas selesai) dan Tunda (snooze 5/10/30 menit).
- RF-10: Jika device restart, alarm harus dire-schedule (implementasi via OS Broadcast/Background job).

### 2.4 UI/UX
- RF-11: Tersedia tampilan daftar tugas (list) dengan filter (semua, hari ini, terlewat).
- RF-12: Tersedia tampilan tambah tugas dengan form sederhana.
- RF-13: Tombol quick-add tersedia di halaman utama.

## 3. Kebutuhan Non-Fungsional
- RNF-1: Respon UI untuk CRUD < 2 detik pada perangkat target.
- RNF-2: Notifikasi dikirim tepat waktu (±5 detik dari waktu alarm).
- RNF-3: Aplikasi harus hemat baterai; background jobs minimal.
- RNF-4: Data disimpan terenkripsi pada storage lokal.
- RNF-5: Bahasa default Indonesia; dukungan internasionalisasi di roadmap.
- RNF-6: Skalabilitas: Struktur data memungkinkan sinkronisasi cloud di masa depan.

## 4. Keterbatasan
- Tidak ada sinkronisasi cloud di MVP.
- Fitur recurring tasks tidak termasuk di MVP (tetapi siap untuk ditambahkan).

## 5. Use Cases (Ringkas)
- UC-1: Buat tugas baru -> set alarm -> notifikasi muncul pada waktu.
- UC-2: Terima notifikasi -> tekan 'Selesai' -> status tugas jadi completed.
- UC-3: Terima notifikasi -> tekan 'Tunda' -> notifikasi muncul lagi sesuai snooze.
