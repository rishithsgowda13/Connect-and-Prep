<div align="center">

# Connect & Prep

**AI-powered academic command center and campus portal uniting students, teachers, parents, and administrators.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%26%20Auth-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)

</div>

---

## Problem & Solution

Engineering students and campus teams often deal with fragmented notes, scattered previous year question papers (PYQs), manual attendance tracking, and disconnected communication between students, faculty, and parents.

**Connect & Prep** consolidates academic resources, AI-assisted exam preparation, real-time collaboration, and institutional workflows into a single web and mobile platform.

---

## Key Features

- **AI Study & Exam Tools:** Groq-powered AI assistant (`Prepcare`), question paper generator, quiz builder, exam predictor, and study roadmap planner.
- **Academic Portals:** Attendance tracking, timetable, CGPA calculator, assignment & homework hubs, digital library borrowing, report cards, and semester analytics.
- **Collaboration & Campus Life:** Discussion forums, doubt-solving board, study zones & marathons, interactive whiteboard, clubs hub, project hub, and placement portal.
- **Role-Based Dashboards:** Dedicated flows for Students, Teachers, Parents, and Admins backed by Supabase Auth + Row Level Security (RLS), with an offline/demo mock mode (`NEXT_PUBLIC_USE_MOCK_SUPABASE=true` and `src/services/mockBackend.js`) for local previews without a live database.
- **Security & Privacy:** HMAC-SHA256 anonymous feedback route, server-side PDF/image metadata stripping (`pdf-lib` & `sharp`), and server-enforced Supabase session checks.
- **Flutter Mobile Companion (`mobile_app/`):** Cross-platform mobile client connecting to Supabase and Groq AI via compile-time `--dart-define` environment variables.

---

## System Architecture

```mermaid
flowchart TD
  Web["Next.js 16 Web App (React 19)"] -->|"App Router & API Routes"| API["Next.js API Layer (/api/*)"]
  Mobile["Flutter Mobile App (mobile_app/)"] -->|"Supabase SDK"| Supa["Supabase (Auth, Postgres, RLS, Realtime)"]
  API -->|"Server Client"| Supa
  API -->|"AI & Payments"| Ext["Groq AI / Razorpay / Twilio"]
  Web -->|"Offline Demo Mode"| Mock["Mock Backend (src/services/mockBackend.js)"]
```

---

## Project Structure

```text
Connect-and-Prep/
├── src/
│   ├── app/                  # Next.js App Router pages & /api/* endpoints
│   ├── components/           # Auth, layout, and feature modules
│   ├── context/              # Auth, Supabase, and Theme providers
│   ├── hooks/                # Realtime messaging hooks
│   ├── services/             # API client and mockBackend demo layer
│   └── utils/                # Supabase SSR/MFA helpers, validation, CORS
├── mobile_app/               # Flutter mobile application
├── supabase/                 # SQL schemas, RLS policies, and migrations
├── docs/                     # Architecture and schema documentation
├── public/                   # Static assets and service worker
├── .env.example              # Environment variable template
└── package.json
```

---

## Local Setup

### Web Application (Next.js)

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishithsgowda13/Connect-and-Prep.git
   cd Connect-and-Prep
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Set `NEXT_PUBLIC_USE_MOCK_SUPABASE=true` to run in offline demo mode, or provide your Supabase, Groq, and Razorpay keys.

4. **Start the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.

### Mobile Application (Flutter)

```bash
cd mobile_app
flutter pub get
flutter run \
  --dart-define=SUPABASE_URL=https://your-project-id.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=your_supabase_anon_key \
  --dart-define=GROQ_API_KEY=your_groq_api_key
```

---

## Team / Contributors

**Connect & Prep** was built collaboratively by:

- **Rishith S Gowda** — [GitHub](https://github.com/rishithsgowda13)
- **Riddhi Singh** — [GitHub](https://github.com/riddhisingh10)
- **Srinivas P** — [GitHub](https://github.com/srinivas2s)
- **Bharath Kumar A** — [GitHub](https://github.com/bharathkumar000)

*This repository maintains the consolidated build of the platform.*

---

## License

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Connect and Prep Contributors.
