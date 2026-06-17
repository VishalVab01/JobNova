# JobNova

JobNova is an AI-assisted job search workspace built with Next.js, TypeScript, and InsForge. It helps candidates maintain a structured profile, discover relevant jobs, score roles against their background, research companies, and generate tailored resume material from one dashboard.

> Attribution: this project is derived from the open-source `adrianhajdin/job_pilot` project. The original upstream repository is available at https://github.com/adrianhajdin/job_pilot. Keep this notice when publishing derivatives so the provenance of the work remains clear.

## Features

- Profile management for experience, skills, target roles, salary expectations, and resume upload.
- Job discovery through the Adzuna API with saved matches in a persistent job inventory.
- AI match scoring that compares job descriptions against the candidate profile.
- Company research workflows powered by OpenAI and Browserbase/Stagehand.
- Dashboard analytics for jobs, applications, match quality, and recent activity.
- Resume generation and download endpoints using React PDF.
- Authentication, database, and storage integration through InsForge.
- Product analytics hooks through PostHog.

## Tech Stack

- **Framework:** Next.js 16 App Router, React 19, TypeScript
- **Styling:** Tailwind CSS 4
- **AI:** OpenAI API
- **Automation:** Browserbase, Stagehand, Playwright Core
- **Backend services:** InsForge SDK
- **Analytics:** PostHog
- **PDF generation:** `@react-pdf/renderer`
- **Validation:** Zod

## Project Structure

```text
app/                 Next.js routes, pages, layouts, and API handlers
actions/             Server actions
agent/               Agent research workflow
components/          UI components organized by feature area
context/             Product, architecture, design, and implementation notes
lib/                 Shared service clients and utilities
migrations/          Database migrations
public/              Static images and assets
types/               Shared TypeScript types
```

## Prerequisites

- Node.js 20 or newer
- npm
- Git
- Accounts and API credentials for InsForge, OpenAI, Browserbase, and Adzuna
- PostHog credentials, optional for analytics

## Getting Started

Install dependencies:

```bash
npm install
```

Create a local environment file:

```bash
cp .env.example .env
```

Fill in the required values:

```env
NEXT_PUBLIC_INSFORGE_URL=
NEXT_PUBLIC_INSFORGE_ANON_KEY=

NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=https://eu.i.posthog.com

OPENAI_API_KEY=

BROWSERBASE_API_KEY=
BROWSERBASE_PROJECT_ID=

ADZUNA_APP_ID=
ADZUNA_APP_KEY=
```

Run the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Database Setup

Apply the SQL files in `migrations/` to your InsForge database in timestamp order:

1. `20260603114532_create-profiles.sql`
2. `20260603114534_create-agent-runs.sql`
3. `20260603114535_create-jobs.sql`
4. `20260603114536_create-agent-logs.sql`
5. `20260603114724_create-storage-rls.sql`
6. `20260605000000_add-company-research-to-jobs.sql`

## Available Scripts

```bash
npm run dev      # Start the local development server
npm run build    # Create a production build
npm run start    # Run the production server
npm run lint     # Run ESLint
```

## Environment Notes

- Keep `.env` out of version control.
- Use `.env.example` as the public template for required configuration.
- Browser automation features require valid Browserbase credentials and may need additional setup for session handling.
- AI scoring and research features require a valid OpenAI API key.

## Deployment

The app can be deployed to Vercel or any Node-compatible hosting provider that supports Next.js. Configure the same environment variables in the hosting dashboard before deploying.

## License And Provenance

This repository is a derivative of `adrianhajdin/job_pilot`. Review the upstream repository before publishing or distributing this project to confirm license and attribution requirements. If you add a license to this repository, make sure it is compatible with the upstream project's terms.
