# 🎯 JobAssist — Placement Preparation Platform

A full-stack placement-preparation workspace for students preparing for internships, campus placements, and entry-level software roles. JobAssist brings DSA tracking, upcoming coding contests, hackathon discovery, interview resources, AI-powered resume feedback, and a STAR-format mock interview into one dashboard.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61dafb?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2d3748?logo=prisma)
![Database](https://img.shields.io/badge/Database-TiDB%20%2F%20MySQL--compatible-4479A1?logo=mysql)
![AI](https://img.shields.io/badge/AI-Gemini-4285F4?logo=google)

**Live application:** https://job-assist-bice.vercel.app/

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Core Workflows](#core-workflows)
- [Data Model](#data-model)
- [API Routes and Server Actions](#api-routes-and-server-actions)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [Database Setup](#database-setup)
- [Deployment Notes](#deployment-notes)
- [Security and Reliability](#security-and-reliability)
- [Possible Future Improvements](#possible-future-improvements)

## Overview

JobAssist is designed to reduce the number of separate tools students need during placement preparation. Instead of tracking practice in spreadsheets, finding contests across multiple websites, and manually reviewing a resume, users can manage these activities from a single authenticated dashboard.

The application uses **Next.js as a full-stack framework**. React components provide the interface, while App Router pages, Route Handlers, and Server Actions perform server-side work. Prisma handles database access, NextAuth manages Google sign-in, and Gemini powers AI-based resume feedback and mock interviews.

## Features

### 🧩 DSA Problem Bank

- Browse a curated collection of coding problems.
- Organize practice using a Kanban-style workflow.
- Track each problem through statuses such as unseen, unsolved, needs revision, and mastered.
- Associate progress with the signed-in user rather than storing one shared status for everyone.
- Persist status changes through a Next.js Server Action and Prisma upsert.

### 🏁 Contest Tracker

- Retrieve upcoming contests from the [Clist API](https://clist.by/).
- Focus on Codeforces, CodeChef, and LeetCode contests.
- Normalize contest dates and metadata for display in the dashboard.
- Cache the external fetch using Next.js revalidation (`revalidate: 300`, or five minutes) to avoid repeatedly requesting the same data.

### 🚀 Hackathon Radar

- Display hackathon and coding-opportunity details, including organizer, deadline, tags, and registration URL.
- Read opportunity records from the database through Prisma.
- Keep opportunity data available in a dedicated dashboard view.

### 📚 Interview Experience Archives

- Browse concise interview-experience summaries and key topics.
- Link to the original full article for additional context.
- The current `/dashboard/archives` route redirects to the contests view; the interview-experience model and seed data are present in the repository for the archive content.

### 📄 AI Resume / ATS Scanner

- Accept a resume PDF through a server-side API route.
- Extract text using `pdf-parse`.
- Send the extracted content and analysis instructions to Gemini 2.5 Flash.
- Return structured feedback such as an overall score, verdict, matched and missing keywords, section-level feedback, and suggestions.
- Retry Gemini requests when the API responds with rate limiting (HTTP 429).

> The current resume API returns the analysis to the client. Although the Prisma schema defines a `ResumeScan` model, the current route does not persist each scan to that model.

### 🗣️ STAR Mock Interview

- Provide a chat-style behavioral interview practice experience.
- Send the conversation history to a server-side Route Handler.
- Use Gemini 2.5 Flash to guide the interview and provide STAR-oriented feedback.
- Retry rate-limited model requests with increasing delays.
- Keep the Gemini API key on the server rather than exposing it in client-side code.

### 👤 Authentication, Onboarding, and Profile

- Sign in with Google through NextAuth.
- Store user and provider-account information through the Prisma adapter.
- Use JWT-based sessions and enrich the session with the user ID and onboarding-completion status.
- Collect profile details during onboarding and provide profile read/update endpoints.
- Protect dashboard and onboarding flows through the application's proxy/authentication checks.

### 🎨 Dashboard Experience

- A consolidated dashboard for preparation progress and tools.
- Responsive React UI, reusable components, icons, and motion effects.
- Theme support through `next-themes`.

## Architecture

```text
┌───────────────────────────────────────────────────────────────┐
│                         User's Browser                        │
│       Next.js / React UI · Dashboard · Forms · Kanban          │
└──────────────────────────────┬────────────────────────────────┘
                               │ HTTPS / Next.js App Router
┌──────────────────────────────▼────────────────────────────────┐
│                    Next.js Full-Stack App                     │
│                                                               │
│  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │ App Router Pages│  │ Route Handlers   │  │ Server       │ │
│  │ and UI          │  │ /api/*            │  │ Actions      │ │
│  └─────────────────┘  └─────────┬────────┘  └──────┬───────┘ │
│                                 │                  │         │
│  ┌──────────────────────────────▼──────────────────▼───────┐ │
│  │ NextAuth · Validation · Server-side integrations         │ │
│  └──────────────────────────────┬───────────────────────────┘ │
│                                 │ Prisma ORM                  │
└─────────────────────────────────┼─────────────────────────────┘
                                  │
                   ┌──────────────▼──────────────┐
                   │ TiDB Cloud / MySQL-compatible│
                   │ Users · Problems · Progress  │
                   │ Hackathons · Interview data  │
                   └──────────────────────────────┘

        External services called from server-side code
        ┌────────────────────┐  ┌────────────────────────┐
        │ Google OAuth       │  │ Gemini 2.5 Flash       │
        │ NextAuth           │  │ Resume + STAR interview│
        └────────────────────┘  └────────────────────────┘
        ┌────────────────────┐
        │ Clist API          │
        │ Upcoming contests  │
        └────────────────────┘
```

### Request lifecycle examples

**Updating a problem status**

1. The user moves a card in the Kanban board.
2. The client invokes `updateProblemStatus`.
3. The Server Action checks the authenticated session and obtains the user ID.
4. Prisma performs an `upsert` for the `(userId, problemId)` pair.
5. The database stores the user's status for that problem.

**Scanning a resume**

1. The browser submits the PDF to `/api/resume-ats` as form data.
2. The server validates the upload and extracts its text with `pdf-parse`.
3. The server calls Gemini and parses the model's structured response.
4. The API returns the analysis to the UI. The current route does not save the scan in the database.

**Loading contests**

1. A server-rendered dashboard route calls `getUpcomingContests()`.
2. The server requests contest data from Clist using server-side credentials.
3. Results are filtered to the supported contest platforms and sorted by start time.
4. Next.js reuses the fetched response for up to five minutes according to the configured revalidation period.

## Technology Stack

| Layer | Technologies | Responsibility |
|---|---|---|
| Frontend | React 19, TypeScript, Next.js App Router | Pages, forms, dashboard UI, interactive components |
| Styling and interaction | Tailwind CSS, Framer Motion, Lucide React | Styling, animation, icons |
| Authentication | NextAuth.js, Google OAuth, Prisma Adapter | Sign-in, sessions, user/account persistence |
| Server-side application | Next.js Route Handlers and Server Actions | API endpoints and authenticated mutations |
| ORM | Prisma 7 | Typed database queries and schema management |
| Database adapter | `@tidbcloud/prisma-adapter` | Prisma connectivity to TiDB Cloud |
| Database | TiDB Cloud using the MySQL-compatible Prisma provider | Persistent application data |
| AI | Gemini 2.5 Flash API | Resume analysis and STAR mock interview |
| External data | Clist API | Upcoming coding contests |
| PDF parsing | `pdf-parse` | Extract text from uploaded PDF resumes |
| Deployment | Vercel configuration present in repository | Next.js hosting |

## Project Structure

```text
jobAssist/
├── app/
│   ├── actions/
│   │   └── problemActions.ts       # Authenticated problem-status Server Action
│   ├── api/
│   │   ├── auth/[...nextauth]/     # NextAuth GET/POST route
│   │   ├── onboarding/             # Save onboarding information
│   │   ├── profile/                # Read and update profile
│   │   ├── resume-ats/             # PDF extraction and Gemini analysis
│   │   └── star-mock/              # Gemini-powered mock interview API
│   ├── dashboard/
│   │   ├── archives/               # Interview archive route
│   │   ├── components/             # Dashboard navigation and user UI
│   │   ├── contests/               # Contest tracker and Clist integration
│   │   ├── hackathons/             # Hackathon listing
│   │   ├── mock/                   # STAR mock-interview interface
│   │   ├── problem-bank/            # DSA problem bank page
│   │   ├── profile/                # User profile page
│   │   ├── resume-ats/             # Resume scanner interface
│   │   ├── layout.tsx              # Shared dashboard layout
│   │   └── page.tsx                # Main dashboard
│   ├── login/                      # Login page
│   ├── onboarding/                 # Profile onboarding UI
│   ├── signup/                     # Sign-up entry page
│   ├── globals.css                 # Global styles
│   ├── layout.tsx                  # Root layout and providers
│   └── page.tsx                    # Public landing page
├── components/
│   ├── AuthProvider.tsx            # NextAuth session provider
│   ├── KanbanBoard.tsx             # DSA workflow board
│   ├── ThemeProvider.tsx           # Theme context/provider
│   └── ThemeToggle.tsx             # Theme switcher
├── lib/
│   ├── auth.ts                     # NextAuth configuration and callbacks
│   └── prisma.ts                   # Prisma client and TiDB adapter setup
├── prisma/
│   ├── migrations/                 # Database migration history
│   ├── schema.prisma               # Models and relations
│   ├── seed.ts                     # Seed script
│   └── migration_lock.toml
├── public/                         # Static assets
├── types/                          # Shared TypeScript / NextAuth types
├── problems.json                   # Problem seed data
├── experiences.json                # Interview experience seed data
├── hackathons.json                 # Hackathon seed data
├── proxy.ts                        # Authentication and route access checks
├── prisma.config.ts                # Prisma CLI configuration
├── next.config.ts                  # Next.js configuration
├── package.json
└── README.md
```

## Core Workflows

### 1. Authentication and onboarding

- NextAuth uses Google OAuth as its provider.
- The Prisma adapter persists user and provider-account records.
- The configured session strategy is JWT.
- The JWT callback adds the user ID to the token; the session callback exposes the ID and onboarding status to the application.
- Onboarding writes profile fields to the `User` record and marks onboarding complete.

### 2. Per-user DSA progress

`Problem` contains shared problem metadata. `Submission` stores a user's status for a particular problem. The schema enforces a unique `(userId, problemId)` pair, so a user has one progress record per problem. The Server Action uses Prisma `upsert` to create or update that record.

### 3. AI-assisted preparation

Both AI features call Gemini from server-side API routes. The resume endpoint parses PDF text before making its request; the mock-interview endpoint sends the chat history. The routes include handling for API errors and retries for rate-limit responses. Keep API credentials in environment variables and never commit them.

### 4. External contest data

The contest integration reads Clist credentials from the environment, requests upcoming events, maps supported resources to Codeforces, CodeChef, or LeetCode, sorts by start time, and uses Next.js fetch revalidation for a five-minute cache window.

## Data Model

The Prisma schema defines the following models:

| Model | Purpose | Key relationships / constraints |
|---|---|---|
| `User` | Identity and profile fields | Has accounts, sessions, submissions, and an optional resume-scan relation |
| `Account` | OAuth provider account data | Belongs to `User`; provider and provider-account ID are unique together |
| `Session` | Adapter-compatible session model | Belongs to `User`; session token is unique |
| `VerificationToken` | Verification token records | Unique token and identifier/token pair |
| `Problem` | Shared DSA problem catalogue | Has many submissions |
| `Submission` | Per-user problem status | Unique `(userId, problemId)`; indexed by both foreign keys |
| `InterviewExperience` | Interview summary and source URL | Stores company, role, date, topics, summary, and source link |
| `Hackathon` | Hackathon listing details | Stores organizer, deadline, tags, and registration URL |
| `ResumeScan` | Intended persisted resume-analysis data | One-to-one with user in the schema; current API route does not write to it |

The repository's current Prisma schema declares `provider = "mysql"`, and the Prisma client setup uses the TiDB Cloud adapter. Configure a compatible database and adapter consistently with this checked-in version before applying migrations. If your deployed branch has since migrated to PostgreSQL/Supabase, update this section and the setup instructions to match that branch.

## API Routes and Server Actions

| Route / action | Method | Purpose |
|---|---|---|
| `/api/auth/[...nextauth]` | `GET`, `POST` | NextAuth sign-in and callback handling |
| `/api/onboarding` | `POST` | Save onboarding details for the authenticated user |
| `/api/profile` | `GET`, `PUT` | Read and update the signed-in user's profile |
| `/api/resume-ats` | `POST` | Accept a PDF, extract text, and return Gemini resume feedback |
| `/api/star-mock` | `POST` | Submit mock-interview conversation messages to Gemini |
| `updateProblemStatus(problemId, newStatus)` | Server Action | Authenticated upsert of a user's problem status |

These endpoints are implemented with Next.js Route Handlers rather than a separate Express or FastAPI service.

## Environment Variables

Create a `.env` file in the project root. The uploaded source does not include a checked-in `.env.example`; use the names below and obtain values from the relevant service dashboards.

| Variable | Required for | Description |
|---|---|---|
| `DATABASE_URL` | Database access | Connection URL for the configured TiDB Cloud / MySQL-compatible database used by the current source |
| `GOOGLE_CLIENT_ID` | Google sign-in | OAuth client ID from Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | Google sign-in | OAuth client secret from Google Cloud Console |
| `NEXTAUTH_SECRET` | NextAuth | Strong random secret used to protect session/token data |
| `GEMINI_API_KEY` | Resume scanner and mock interview | Gemini API key |
| `CLIST_USERNAME` | Contest tracker | Clist API username |
| `CLIST_API_KEY` | Contest tracker | Clist API key |

Example `.env` template (replace every placeholder; do not commit real credentials):

```dotenv
DATABASE_URL="your_database_connection_url"
GOOGLE_CLIENT_ID="your_google_oauth_client_id"
GOOGLE_CLIENT_SECRET="your_google_oauth_client_secret"
NEXTAUTH_SECRET="replace_with_a_long_random_secret"
GEMINI_API_KEY="your_gemini_api_key"
CLIST_USERNAME="your_clist_username"
CLIST_API_KEY="your_clist_api_key"
```

For Google OAuth, add the correct local and deployed callback URLs in the Google Cloud OAuth configuration. The usual NextAuth callback path is `/api/auth/callback/google`; the origin must match the environment where the app is running.

## Local Development

### Prerequisites

- Node.js compatible with the installed Next.js version
- npm
- A database compatible with the Prisma schema and configured adapter
- Google OAuth credentials for sign-in
- Gemini API key for AI features
- Clist API credentials for live contest data

### Install and run

```bash
# 1. Enter the project directory
cd jobAssist

# 2. Install dependencies
npm install

# 3. Add environment variables
# Create .env in the project root and populate the variables listed above.

# 4. Generate Prisma Client
npx prisma generate

# 5. Apply the existing migrations to your configured database
npx prisma migrate deploy

# 6. (Optional) Seed the database with the bundled data
npx prisma db seed

# 7. Start the development server
npm run dev
```

Open http://localhost:3000.

Useful scripts:

```bash
npm run dev       # Start Next.js development server
npm run build     # Create a production build
npm run start     # Serve the production build
npm run lint      # Run ESLint
```

If Prisma commands fail, first verify that `DATABASE_URL`, the Prisma datasource provider, and the adapter in `lib/prisma.ts` all target the same database engine. The uploaded source uses the TiDB adapter with a MySQL Prisma provider, so PostgreSQL connection strings are not interchangeable with this version.

## Database Setup

- The schema lives in `prisma/schema.prisma`.
- Migration SQL is versioned in `prisma/migrations/`.
- Seed logic is in `prisma/seed.ts`, with seed data also stored in JSON files at the project root.
- `postinstall` runs `prisma generate`, so installation regenerates the client.
- The Prisma client is reused through `globalThis` outside production to avoid unnecessary client instances during development hot reloads.

For schema changes, update the Prisma schema and create a migration using the appropriate development database. Review the generated migration before deploying it. Do not run destructive schema commands against production without a backup and an explicit migration plan.

## Deployment Notes

The repository includes Vercel project metadata and is structured as a Next.js application. A typical deployment flow is:

1. Push the project to a Git repository connected to Vercel.
2. Configure all required environment variables in Vercel for the correct environment.
3. Confirm the database connection URL works from the deployment environment.
4. Ensure migrations have been applied to the production database.
5. Deploy and test Google OAuth, the dashboard, contest retrieval, and both Gemini-powered routes.

External API keys must be configured as server-side environment variables. Avoid exposing secrets through variables prefixed with `NEXT_PUBLIC_`.

## Security and Reliability

- Authentication is handled through NextAuth and Google OAuth.
- Server-side profile and problem-progress operations check for an authenticated user.
- Problem progress is scoped by user ID and constrained by a unique user/problem pair.
- Gemini and Clist credentials are read from environment variables and used by server-side code.
- The contest request uses a five-minute revalidation window.
- AI endpoints handle API failures and retry rate-limited Gemini requests.

Before production use at larger scale, consider adding explicit request-size limits and stricter PDF validation, per-user rate limiting for AI endpoints, structured logging/monitoring, and persistence/retention controls if resume scans are later stored.

## Possible Future Improvements

- Persist resume scan history through the existing `ResumeScan` model if scan history is a product requirement.
- Add per-user AI usage limits and request throttling.
- Add automated tests for authentication, API validation, and problem-status updates.
- Add an explicit `.env.example` containing placeholders only.
- Add database backup and migration checks to the deployment pipeline.
- Re-enable or implement a dedicated interview-archives page if that feature is intended to be accessible from the current dashboard.

## License

No license file was present in the uploaded project archive. Add a `LICENSE` file if you intend to distribute the project under a specific open-source license.
