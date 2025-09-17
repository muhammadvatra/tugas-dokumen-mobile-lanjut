# SDD - Dokumen Desain Perangkat Lunak (MVP)

## 1. Arsitektur Sistem
Aplikasi mobile mengikuti arsitektur berlapis (layered):

- **Presentation Layer**: UI components (Flutter widgets / React Native components).
- **Service Layer**: Business logic (TaskService, NotificationService, Scheduler).
- **Data Layer**: Repository & local DB (SQLite + ORM ringan seperti floor/sembast untuk Flutter).

Diagram aliran data (high-level):
UI -> TaskService -> TaskRepository -> SQLite
NotificationService -> OS Alarm Manager / Background service -> Notification Center

## 2. Pilihan Teknologi
- Framework cross-platform: **Flutter** (direkomendasikan) atau React Native.
- Bahasa: Dart (Flutter) atau TypeScript/JS (React Native).
- DB lokal: **SQLite** (pakai package/ORM yang mendukung migrations).
- Notifikasi & background: Android AlarmManager/WorkManager, iOS UNNotification, dan FCM untuk skenario tertentu.
- Pilihan integrasi: Firebase Auth (opsional), Firebase Cloud Messaging (opsional untuk remote), Crashlytics.

## 3. Komponen & Modul
1. **UI Modules**
   - HomeScreen (ListView + filter)
   - TaskDetailScreen (lihat & edit)
   - AddEditTaskScreen (form input)
   - SettingsScreen (opsi notifikasi, snooze defaults)
2. **Services**
   - TaskService: CRUD + business rules (validasi waktu).
   - NotificationService: Schedule, reschedule, cancel notifications.
   - Scheduler: Re-schedule after device reboot / app update.
3. **Data**
   - TaskRepository: Interface CRUD, mapping ke DTO/entity.
   - LocalDBManager: handle migrations & encryption.

## 4. Sequence Diagrams (ringkas dalam teks)
- **Menambah Tugas**:
  1. User submits form -> UI calls TaskService.createTask()
  2. TaskService validates -> TaskRepository.insert(task)
  3. TaskRepository returns task_id -> NotificationService.schedule(task)
  4. NotificationService registers alarm with OS scheduler.

- **Alarm Triggered**:
  1. OS triggers scheduled alarm -> app receives event (background)
  2. NotificationService builds notification payload -> show local notification
  3. User taps action (Selesai) -> NotificationService marks task completed -> update DB

## 5. Detail Implementasi Alarm
- Android: WorkManager/AlarmManager + BroadcastReceiver untuk memastikan alarm survive reboot.
- iOS: UNUserNotificationCenter dengan proper request content & trigger.
- Snooze: implementasi lokal, buat multiple Notification entries atau update existing trigger.

## 6. Keamanan & Storage
- Enkripsi DB lokal (SQLCipher pada native layer atau plugin ORM dengan enkripsi).
- Jangan simpan password plaintext.
- Permissions: minta izin notifikasi saat onboarding.
