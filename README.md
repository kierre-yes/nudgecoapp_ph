# Nudge

Nudge is an integrated financial and career management platform designed for students and fresh graduates. It streamlines personal budgeting and professional development, providing actionable insights through a centralized dashboard.

## Core Features

- **Personal Budgeting:** Track income, expenses, and savings with category-based management.
- **Career Planning:** Map out professional goals, skill development, and certifications.
- **Application Tracking:** Manage job hunt pipelines from planning to interview stages.
- **Unified Analytics:** Visualize spending trends alongside career readiness progress.
- **Behavioral Nudges:** Receive data-driven alerts on budget limits and career milestones.

## Technical Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + shadcn/ui (Radix UI engine)
- **Backend:** Supabase (Auth, Postgres, Realtime)
- **Data Layer:** Drizzle ORM
- **Validation:** Zod
- **Analytics:** PostHog

## Architecture

The project follows a layered architecture to ensure separation of concerns:

- **Presentation:** Next.js pages, server components, and Tailwind-styled UI primitives.
- **Application:** Server Actions handling business logic, validation, and session state.
- **Data:** Supabase PostgreSQL with type-safe operations via Drizzle ORM.

## Local Setup

### Prerequisites

- Node.js 18+
- Supabase account

### Installation

1. Clone and install dependencies:
   ```bash
   git clone [repository-url]
   cd nudge
   npm install
   ```

2. Environment configuration:
   Create a `.env.local` file:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=[your-url]
   NEXT_PUBLIC_SUPABASE_ANON_KEY=[your-key]
   DATABASE_URL=[your-postgres-url]
   NEXT_PUBLIC_POSTHOG_KEY=[your-key]
   NEXT_PUBLIC_POSTHOG_HOST=[your-host]
   ```

3. Initialize database:
   ```bash
   npx drizzle-kit push
   ```

4. Development:
   ```bash
   npm run dev
   ```

## Development Roadmap

- **Week 1:** Authentication, user onboarding, and core budget/career CRUD operations.
- **Week 2:** Dashboard integration, analytics event tracking, and UI refinement.

## License

MIT
