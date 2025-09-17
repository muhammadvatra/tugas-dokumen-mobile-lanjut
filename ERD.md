# ERD - Entitas & Relasi (MVP)

## Entitas Utama
1. **User**
- user_id (UUID) - PK
- nama (string)
- email (string, unique, optional untuk guest)
- password_hash (string, optional)
- created_at (datetime)
- updated_at (datetime)

2. **Task**
- task_id (UUID) - PK
- user_id (UUID) - FK -> User.user_id
- judul (string)
- deskripsi (text, optional)
- tanggal_deadline (date, optional)
- waktu_alarm (datetime, optional)
- status (enum: pending, completed, snoozed, cancelled)
- priority (enum: high, medium, low)
- is_recurring (bool, default false) - untuk roadmap
- created_at (datetime)
- updated_at (datetime)

3. **Notification**
- notif_id (UUID) - PK
- task_id (UUID) - FK -> Task.task_id
- waktu_trigger (datetime)
- status (enum: pending, sent, dismissed)
- action_taken (enum: none, completed, snoozed)
- created_at (datetime)

## Relasi
- User 1 --- N Task
- Task 1 --- N Notification (support untuk snooze / multiple triggers jika recurring di masa depan)

## Catatan Implementasi
- Gunakan UUID untuk memudahkan sinkronisasi ke cloud nanti.
- Indeks: index pada user_id, tanggal_deadline untuk query cepat.
