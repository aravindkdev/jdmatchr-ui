
# JDMatchR — AI Resume Analysis Experience

**Understand your role fit. Identify gaps. Improve your next application.**

The frontend for JDMatchR, an AI-assisted resume and job-description analysis application built with **Next.js, React and TypeScript**.

This repository focuses on the user experience: document submission, authentication, structured insight presentation and visual analysis dashboards.

**Backend:** [JDMatchR Core](https://github.com/aravindkdev/jdmatchr-core)

---

## Features

### Resume & Job Analysis

- Upload a PDF resume.
- Enter the target job title and job description.
- Submit documents for AI-assisted analysis.
- Review structured recommendations and alignment insights.

### Visual Insights

- Indicative resume-match and ATS-oriented scores.
- Skill and experience alignment breakdowns.
- Matched and missing keyword analysis.
- Resume-improvement suggestions.
- Interview preparation topics.
- Radar charts, score visualisations and insight panels.

### User Experience

- Authentication screens and session handling.
- Dashboard and analysis history.
- Individual insight-detail pages.
- Responsive navigation and theme support.

## Technology Stack

| Category | Technology |
|---|---|
| Framework | Next.js 15 |
| UI | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Authentication | NextAuth.js |
| Forms | React Hook Form, Zod |
| Charts | Recharts |
| Components | Radix UI |
| Icons | Lucide |
| Backend integration | Spring Boot REST API |

## Application Architecture

```text
Browser
   |
   v
Next.js Application
   |
   +-- Authentication
   +-- Resume Submission
   +-- Insights Dashboard
   +-- Analysis History
   |
   v
Next.js API Routes
   |
   v
JDMatchR Spring Boot API
   |
   +-- AI Analysis
   +-- PostgreSQL Persistence
```

The frontend delegates document analysis and persistence to the separate backend application.

## Local Development

### Requirements

- Node.js compatible with Next.js 15
- npm
- Running [JDMatchR backend](https://github.com/aravindkdev/jdmatchr-core)
- Google OAuth credentials for the configured Google sign-in flow

Clone and install:

```bash
git clone https://github.com/aravindkdev/jdmatchr-ui.git
cd jdmatchr-ui
npm install
```

Create `.env.local`:

```dotenv
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-local-secret

GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

SPRING_BOOT_API_URL=http://localhost:8080
```

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:3000`.

Build:

```bash
npm run build
```

Backend authentication and frontend session configuration must be compatible for protected requests to succeed.

## Main Application Areas

```text
src/
├── app/
│   ├── (auth)/         # Login and registration
│   ├── (dashboard)/    # Analysis, history and insights
│   └── api/            # Next.js API routes
├── components/
│   ├── features/       # Analysis, authentication and insights
│   ├── layout/         # Application shell
│   └── ui/             # Reusable interface components
├── lib/                # Auth and application utilities
└── types/              # TypeScript contracts
```

## Project Scope

Core analysis and insight interfaces are represented in the repository. The **Design Studio** screen remains a coming-soon feature.

JDMatchR demonstrates the frontend engineering required to turn AI-generated analysis into a structured, navigable user experience.

---

**Built by [Aravind Kumar](https://github.com/aravindkdev)**
