# PetTag QR — Implementation Plan

## 1. Goal

- **Domain:** PetTag QR
- **Problem & Solution:** Create a smart QR tag for a pet's collar. Anyone who finds a lost pet can scan the tag to view medical/allergy notes and contact the owner without revealing the owner's personal phone number.
- **Outcome:** Lost pets are reunited with owners quickly while personal contact details stay private, and finders immediately see allergies, medical conditions, and care instructions for safe handling.
- **Working Folder:** `Source-Code/` (Flutter project targeting Android and Web)
- **App / Package:** `pettag_qr` (`com.example.pettag_qr`)

---

## 2. Screens & Bottom Navigation

### Bottom Navigation Bar (Material 3 `NavigationBar`)
1. **Pets** → `HomeScreen`
2. **QR Tag** → `QrTagScreen`
3. **Scan** → `FinderScanScreen`
4. **Alerts** → `InboxSettingsScreen`

### Screens (one line each)
- **`HomeScreen` (Pets):** Lists saved pets with safe/lost status, allergy badges, and quick access to each pet's QR tag or editor.
- **`PetEditScreen` (Add/Edit Pet):** Creates or edits pet details, allergies, medical notes, medications, vet clinic, emergency care notes, and private owner contact (stored locally, excluded from QR).
- **`QrTagScreen` (QR Tag):** Displays the scannable collar QR tag, Lost Mode toggle, printable collar-card preview, and raw Payload Privacy Inspector proving no personal number is encoded.
- **`FinderScanScreen` (Scan):** Decodes a scanned/pasted PetTag QR payload (with built-in sample tags for web/demo use) and highlights allergy and medical alerts prominently.
- **`PrivateContactScreen` (Masked Contact):** Lets a finder send a sighting message or callback request via the pet's anonymous relay tag ID without seeing the owner's personal phone number.
- **`InboxSettingsScreen` (Alerts & Settings):** Shows received finder sighting logs, Light/Dark theme switch, QR privacy field toggles, and local private-vault status.

---

## 3. Data Model & Offline-First Persistence

Local persistence uses **`shared_preferences`** storing JSON-serialized collections so the app works completely offline on both **Android** and **Web (Chrome)** with zero native database friction.

### Core Models
- **`PetProfile`**
  - `id`: String (unique local ID)
  - `relayTagId`: String (public masked proxy ID, e.g., `PT-4829-KX`)
  - `name`: String
  - `species`: String (`Dog`, `Cat`, `Other`)
  - `breed`: String
  - `colorMarkings`: String
  - `weightKg`: double?
  - `isLost`: bool
  - `allergies`: List<String>
  - `medicalNotes`: List<MedicalNote>
  - `medications`: List<String>
  - `careInstructions`: String
  - `vetClinicName`: String
  - `vetClinicPhone`: String? (optional public clinic line — never owner's personal line)
  - `ownerDisplayAlias`: String (e.g., `"Alex (via PetTag Relay)"`)
  - `ownerPrivatePhone`: String (stored in local private vault only — **never** serialized into QR payload)
  - `ownerPrivateEmail`: String (stored locally only — **never** serialized into QR payload)
  - `avatarColorHex`: int
  - `updatedAt`: DateTime
- **`MedicalNote`**
  - `id`: String
  - `title`: String
  - `details`: String
  - `severity`: String (`info`, `caution`, `critical`)
- **`RelayMessage`**
  - `id`: String
  - `petId`: String
  - `relayTagId`: String
  - `finderLabel`: String (optional name/handle)
  - `callbackHint`: String (optional finder note)
  - `message`: String
  - `locationNote`: String
  - `sentAt`: DateTime
  - `status`: String (`queued_local`, `read`)
- **`AppSettings`**
  - `themeMode`: String (`system`, `light`, `dark`)
  - `includeBreedInQr`: bool
  - `includeVetInQr`: bool
  - `includeCareInstructionsInQr`: bool
  - `includeWeightInQr`: bool

### Privacy Guarantee (QR Payload Codec)
`QrPayloadCodec.encodePublicPayload(pet, settings)` builds a compact versioned JSON string (`"v": 1`) containing **only** public-safe emergency fields and `relayTagId`. Unit tests will explicitly assert that `ownerPrivatePhone` and `ownerPrivateEmail` never appear in the encoded QR string.

---

## 4. Theme & Folder Structure

### Material 3 Theme (Light + Dark)
- **Primary:** Warm Teal (`#0F766E` light / `#5EEAD4` dark) — calm, trustworthy pet care
- **Secondary:** Slate Blue (`#334155` / `#94A3B8`)
- **Emergency / Lost / Allergy Accent:** Amber (`#D97706`) & Alert Red (`#DC2626`)
- **Safe Status:** Emerald (`#16A34A`)
- Material 3 (`useMaterial3: true`), rounded cards, high-contrast allergy chips, responsive layout for mobile and Chrome web preview.

### Planned `Source-Code/lib/` Structure
```text
Source-Code/lib/
├── main.dart
├── app.dart
├── core/
│   ├── constants/
│   │   └── app_constants.dart
│   ├── theme/
│   │   └── app_theme.dart
│   └── utils/
│       ├── id_generator.dart
│       └── qr_payload_codec.dart
├── data/
│   ├── models/
│   │   ├── app_settings.dart
│   │   ├── medical_note.dart
│   │   ├── pet_profile.dart
│   │   └── relay_message.dart
│   ├── repositories/
│   │   ├── pet_repository.dart
│   │   ├── relay_message_repository.dart
│   │   └── settings_repository.dart
│   └── seed/
│       └── demo_data.dart
├── features/
│   ├── alerts_settings/
│   │   ├── screens/
│   │   │   └── inbox_settings_screen.dart
│   │   └── widgets/
│   │       └── relay_message_tile.dart
│   ├── finder/
│   │   ├── screens/
│   │   │   ├── finder_scan_screen.dart
│   │   │   └── private_contact_screen.dart
│   │   └── widgets/
│   │       └── allergy_alert_banner.dart
│   ├── pets/
│   │   ├── screens/
│   │   │   ├── home_screen.dart
│   │   │   └── pet_edit_screen.dart
│   │   └── widgets/
│   │       └── pet_card.dart
│   └── qr_tag/
│       ├── screens/
│       │   └── qr_tag_screen.dart
│       └── widgets/
│           ├── collar_tag_card.dart
│           └── payload_privacy_sheet.dart
└── shared/
    └── widgets/
        ├── empty_state_view.dart
        └── status_badge.dart
```

---

## 5. Milestones & Screenshots

| Milestone | Scope / Deliverable | Screenshot |
| --- | --- | --- |
| **M1** | App scaffold, Material 3 light/dark theme, 4-tab bottom navigation, data models, `shared_preferences` repositories, seeded demo pets | `assets/screenshots/01-home-shell.png` |
| **M2** | Pets dashboard, Lost/Safe status toggle, Add/Edit Pet screen with allergies, medical notes, medications, and private owner contact vault | `assets/screenshots/02-pet-profile.png` |
| **M3** | Privacy-safe `QrPayloadCodec`, scannable QR Tag screen (`qr_flutter`), printable collar-tag preview, raw payload Privacy Inspector sheet | `assets/screenshots/03-qr-tag.png` |
| **M4** | Finder Scan screen (paste/decode QR JSON + built-in sample lost-pet tags + camera scan extension point), bold allergy & medical alert view | `assets/screenshots/04-finder-view.png` |
| **M5** | Masked Relay Private Contact flow (send sighting message & location without revealing owner's number) + Alerts/Inbox log with mark-as-read | `assets/screenshots/05-private-contact.png` |
| **M6** | QR privacy field toggles, Light/Dark theme switch, edge-case validation, comprehensive unit & widget tests, final UI polish | `assets/screenshots/06-settings-privacy.png` |

---

## 6. Verification Plan (per milestone)

- Static analysis: `flutter analyze` (target: **0 errors, 0 warnings**)
- Tests: `flutter test` (unit tests for `QrPayloadCodec` privacy redaction, JSON serialization round-trips, repository CRUD; widget tests for dashboard, lost banner, finder allergy display, and masked contact form)
- Runtime preview: `flutter run -d chrome --web-port=8080`
- Screenshot capture (Windows PowerShell) into `assets/screenshots/NN-short-name.png` — if unavailable or failed, record `"screenshot not captured"` verbatim in `CHANGELOG.md`.

---

## 7. Dependencies (Minimal & Web/Android-Safe)

- `shared_preferences` — offline-first local storage (Android + Web)
- `qr_flutter` — pure-Flutter QR rendering (Android + Web)
- *(Optional future add-on once SDK/device ready)* `mobile_scanner` — live camera QR scanning on physical Android devices (web fallback via paste/sample loader remains built in)

---

## 8. Risks & Open Questions

1. **Missing local SDK / tools (verified in Step 1):** `flutter`, `dart`, `adb`, `python` (only inaccessible `WindowsApps` stub), and `opencode` CLI are currently **MISSING** from `PATH`. Code generation, `flutter create`, `flutter analyze`, `flutter test`, Chrome screenshots, and APK/AAB builds require installing Flutter SDK (and Android SDK for APK/AAB).
2. **Nested repository layout:** Your root repo (`26BCS127.git`) currently has staged `160000` gitlinks (`AD Common-Template` and `Am test-application`) while the actual template files live inside `test-application/` (which also has an uncommitted edit in `PROMPT.md`). Decide whether to promote `test-application/` contents (without its `.git/`) to the repo root before committing.
3. **Real masked calling/SMS relay vs. offline-first demo:** True anonymous phone/SMS masking requires a backend relay (e.g., Twilio Proxy / cloud function). Per the offline-first requirement, this app models the relay end-to-end locally with a unique `relayTagId` and local sighting inbox, ready to connect to a relay backend later.
4. **Live camera scanning on Chrome/desktop:** Physical camera QR scanning requires `mobile_scanner` + HTTPS/camera permission; keeping a paste/import + sample tag loader ensures full usability on devices without cameras.
5. **QR payload size:** Long medical histories can make collar QR codes dense and harder to scan when printed small. The codec caps/summarizes optional fields and provides privacy toggles to keep QR codes compact.
