---
date: 2026-12-08
type: plan
tags:
  - plan
  - dicoding
  - onboarding
  - kpi-q4
related-projects:
  - "[[Projects/Dicoding Platform]]"
related-people:
  - "[[People/Krisna]]"
sources:
  - https://www.figma.com/design/BtXY9FVPOqEc2yoUkjNcpM/Marketing-Landing-Pages?node-id=958-837
confidence: stated
ai-first: true
---
# Revamp Onboarding: Scope Q4 2026

## For future agent

This note defines the adjusted Q4 2026 UI scope for [[People/Krisna]]'s Revamp Onboarding task in [[Projects/Dicoding Platform]] (KPI weight reduced from 10% to 5%, cut-off 2026-12-18, Frappe submission 2026-12-17). Only screens `01`–`10` from the `Onboarding (eng)` Figma board are required in Q4 behind a feature toggle in local dev without AI Course Recommender integration; dashboard reminder screens (`11`–`15`) are deferred unless extra time remains.

## Scope Q4 2026 (Keputusan 2026-12-08)

- **Target:** Implementasi UI saja dulu di **local dev** di balik **feature toggle** (tanpa integrasi AI Course Recommender, rilis production menyusul).
- **Wajib masuk (Screens `01`–`10`, Desktop 1440 / Tablet 768 / Mobile 375):**
  1. `01` Buat akun
  2. `02` Verifikasi email
  3. `03` Selamat datang · personalisasi opsional
  4. `04` Tujuan belajar (multi-select)
  5. `05` Bidang minat (multi-select)
  6. `06` Level coding
  7. `07` Waktu belajar
  8. `08` Meracik rencana
  9. `09` Rekomendasi (data statis / fallback kelas populer tanpa AI recommender)
  10. `10` / `10b` Akses penuh (gate ke dashboard / uji coba gratis)
- **Ditunda / opsional jika waktu mencukupi:**
  - `11`–`13` Pengingat personalisasi di Dashboard (pop-up & kartu pengingat) dan `14`–`15` alur lanjutan.
- **Di luar scope Q4:**
  - Integrasi AI Course Recommender (dipisah menjadi KPI eksplorasi 5%).
  - Rilis ke production sebelum cut-off KPI Q4.

## Referensi

- Figma `Onboarding (eng)`: https://www.figma.com/design/BtXY9FVPOqEc2yoUkjNcpM/Marketing-Landing-Pages?node-id=958-837 (diakses 2026-12-08).
- Catatan KPI: `work-at-dicoding/KPI/Q4 2026/Melakukan pengembangan dan improve learning experience melalui revamp Onboarding Dicoding.md`.
