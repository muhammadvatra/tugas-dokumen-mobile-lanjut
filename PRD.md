# PRD - Aplikasi Pencatatan Tugas Mobile (Alarm Reminder) - MVP

**Versi:** 1.0
**Tanggal:** 2025-09-17
**Penulis:** Tim Produk

## Ringkasan Produk
Aplikasi mobile untuk mencatat tugas harian dengan pengingat berbasis alarm. Fokus MVP: membuat, mengedit, menghapus tugas; menyetel alarm; menerima notifikasi lokal walau aplikasi tertutup.

## Tujuan & Sasaran
- Membantu pengguna mengingat tugas penting.
- Menyederhanakan proses pembuatan pengingat sampai maksimal 3 klik.
- Menyediakan UX sederhana untuk meningkatkan retensi.

## Target Pengguna
- Pelajar & mahasiswa
- Pekerja kantoran
- Freelancer & profesional yang butuh manajemen tugas sederhana

## Fitur Utama (MVP)
1. **CRUD Task**: Buat, baca, ubah, hapus tugas.
2. **Detail Task**: Judul, deskripsi, tanggal deadline, waktu alarm, prioritas sederhana (tinggi/sedang/rendah).
3. **Alarm/Reminders**: Set alarm lokal per task; alarm akan memicu notifikasi lokal pada waktu yang ditentukan.
4. **Notifikasi**: Local push notification, dapat menampilkan judul tugas & dua tombol aksi (Selesai / Tunda).
5. **List View**: Daftar tugas yang dapat diurutkan berdasarkan deadline atau prioritas.
6. **Tombol Mulai Cepat (Quick Add)**: Floating Action Button untuk menambah tugas baru cepat.

## Fitur Tambahan (Non-MVP / Roadmap)
- Sinkronisasi cloud multi-device.
- Kategori / tag untuk tugas.
- Integrasi kalender (Google Calendar sync).
- Recurring tasks (berulang harian/mingguan).
- Statistik & pelacakan produktivitas.

## Ukuran Keberhasilan (KPIs)
- 80% pengguna bisa menambahkan & mendapatkan notifikasi dalam ≤3 klik.
- Retensi 7-hari ≥ 20% pada rilis beta.
- Rate bug kritis ≤ 2 per 100 pengguna.

## Batasan Produk (MVP)
- Tidak ada sinkronisasi cloud di MVP.
- Autentikasi dasar opsional (guest mode tersedia).
- Hanya notifikasi lokal (FCM digunakan untuk dukungan background pada iOS/Android jika diperlukan).

## Asumsi
- Pengguna memberi izin notifikasi.
- Perangkat pengguna memiliki setting waktu yang benar.

## Persyaratan Rilis
- Android 10+ dan iOS 14+.
- Bahasa utama: Bahasa Indonesia (dapat ditambahkan bahasa lain di rilis berikutnya).
