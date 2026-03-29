# 🛡️ HireShield

**Anti-cheat hiring platform for the Indian tech market.**
B2B2C | Flutter Web | Supabase | NVIDIA NIM | Agora | Firebase

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter Web (GoRouter + Riverpod + Freezed) |
| Backend | Supabase Edge Functions (Deno/TypeScript) |
| Database | PostgreSQL via Supabase (RLS, 23 tables) |
| Realtime | Supabase Realtime WebSocket |
| Storage | Supabase Storage (avatars + documents) |
| Video | Agora.io Flutter SDK (WebRTC) |
| AI | NVIDIA NIM (meta/llama-3.1-70b-instruct) |
| Eye Track | TensorFlow.js + MediaPipe FaceMesh |
| Push | Firebase Cloud Messaging (FCM) |
| Email | SendGrid via Edge Functions |
| Deploy | Cloudflare Pages |

---

## Quick Start

### Prerequisites
- Flutter 3.22+ (`flutter --version`)
- Dart 3.3+
- A Supabase project (already configured)

### 1. Install Dependencies
```bash
flutter pub get
```

### 2. Generate Code
```bash
dart run build_runner build --delete-conflicting-outputs
```

### 3. Deploy Database Schema
1. Open Supabase Dashboard → SQL Editor
2. Copy contents of `database/schema.sql`
3. Run it (this creates all 23 tables + RLS + seed data)

### 4. Run Locally
```bash
flutter run -d chrome --web-renderer html
```

### 5. Build for Production
```bash
flutter build web --web-renderer html --release
```
Deploy the `build/web/` folder to Cloudflare Pages.

---

## Project Structure

```
lib/
├── main.dart                    # App entry point
├── core/
│   ├── config/
│   │   └── supabase_config.dart # Supabase client + table extensions
│   ├── theme/
│   │   ├── app_colors.dart      # Color tokens
│   │   ├── app_text_styles.dart # Typography (Plus Jakarta Sans + DM Mono)
│   │   └── app_theme.dart       # Material theme
│   ├── router/
│   │   └── app_router.dart      # GoRouter with all routes
│   └── constants/
│       └── app_constants.dart   # All app constants
└── features/
    ├── auth/                    # Phase 2: Register + Login
    ├── candidate/               # Phase 2–4: Dashboard, Profile, Jobs
    ├── company/                 # Phase 2–3: Dashboard, Campaign Wizard
    ├── jobs/                    # Phase 3: Job Feed + Matching
    ├── skill_test/              # Phase 6: MCQ Tests
    ├── interview/               # Phase 7: Anti-cheat Interview Room
    ├── offers/                  # Phase 8: Offer Management
    ├── notifications/           # Phase 9: FCM + In-app
    ├── analytics/               # Phase 9: Dashboards
    └── admin/                   # Phase 10: Secret Admin Panel

database/
└── schema.sql                   # Full 23-table schema with RLS
```

---

## Build Order (61 Tasks, 11 Phases)

| Phase | Focus | Tasks |
|---|---|---|
| 1 | Foundation | Flutter setup, design system, DB |
| 2 | Auth & Profiles | Register, login, profiles |
| 3 | Jobs & Matching | Campaign wizard, match score engine |
| 4 | Applications & Pipeline | Apply flow, Kanban |
| 5 | AI Pre-Screening | NVIDIA NIM edge function + chat UI |
| 6 | Skill Tests | Quiz, grading, verified badges |
| 7 | Interviews | Scheduling, consent, Agora + 5 anti-cheat layers |
| 8 | Offers & Closing | Send, accept/negotiate/decline |
| 9 | Notifications & Analytics | FCM, dashboards |
| 10 | Admin Panel | Lock screen + 9 sections |
| 11 | Polish & Launch | Skeletons, errors, deploy |

---

## Key Design Decisions

- **Desktop only** — minimum 1280×800px, enforced in-app and via CSS
- **Degree never required** — no-degree candidates always get ≥5/10 degree score (inclusive design)
- **No recording** — Agora live only in v1.0, alert log serves as audit trail
- **AI swappable** — NVIDIA → OpenAI → Anthropic without code changes (admin config)
- **Service role server-side only** — Flutter uses anon key, Edge Functions use service role

---

## Environment Variables (for Edge Functions)

Store in Supabase Vault, reference in Edge Functions as `Deno.env.get('KEY')`:

```
SUPABASE_URL=https://zlywncwuayyozrsyiylv.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<your service role key>
NVIDIA_API_KEY=<your nvidia nim key>
AGORA_APP_ID=4cf7f507b320429da656a6649fb635c9
AGORA_APP_CERT=<your agora certificate>
FIREBASE_PROJECT_ID=hiresheild-8d296
SENDGRID_API_KEY=<your sendgrid key>
ADMIN_PASSWORD_HASH=<bcrypt hash of admin password>
```
