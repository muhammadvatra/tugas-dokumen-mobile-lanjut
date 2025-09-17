# Timeline Sprint & Checklist - MVP (8 minggu)

## Ringkasan
Total Durasi: 4 Sprint x 2 minggu = 8 minggu
Tim contoh: 1 PM, 1 Designer, 2 Developer (mobile), 1 QA

## Sprint 1 (Weeks 1-2): Setup & Basic UI
- Setup repo & CI (linting, build pipeline).
- Pilih stack (Flutter recommended).
- Desain UI awal (Figma) untuk Home, Add Task, Task Detail.
- Implementasi: Local DB schema, basic UI screens, CRUD (local, no notifications).
- Deliverable: Working app with CRUD & unit tests for repository layer.

## Sprint 2 (Weeks 3-4): Alarm & Notification
- Integrasi notifikasi lokal (Android & iOS).
- Implement schedule & cancel alarm when task created/deleted/updated.
- Implement action buttons on notification (Complete, Snooze).
- Test: Background/terminated app notification behavior.
- Deliverable: Notifications fired at set time; snooze & complete actions work.

## Sprint 3 (Weeks 5-6): User Management & UX polish
- Implement guest mode + optional login (Firebase Auth if used).
- Settings screen: default snooze durations, notification preferences.
- Improve UI/UX, accessibility, localization strings.
- Deliverable: Polished UI & settings, basic auth flow.

## Sprint 4 (Weeks 7-8): Testing & Release
- Integration & E2E tests.
- Crash & performance testing.
- Beta release to Play Store / TestFlight.
- Collect feedback & bug fixes.
- Deliverable: Beta app published, roadmap for next features.

## Checklist Per Sprint (contoh tugas kecil)
- [ ] Setup repo
- [ ] Implement DB migrations
- [ ] Create UI skeleton
- [ ] Implement CRUD
- [ ] Implement Notifications
- [ ] Implement Re-schedule on reboot
- [ ] Unit tests (>=70% coverage for service layer)
- [ ] E2E tests (critical flows)
- [ ] Prepare release notes & screenshots
