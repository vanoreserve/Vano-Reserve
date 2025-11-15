# Reservation Platform

A production-quality restaurant reservation and time-based discount management platform (Eatigo-style).

## Tech Stack

- **Next.js 15** (App Router, RSC)
- **TypeScript** (strict mode)
- **TailwindCSS**
- **ShadCN UI** components
- **PostgreSQL** with Prisma ORM
- **NextAuth** (Email, Google, Apple, Facebook)
- **Resend** for emails
- **Vercel** deployment

## Getting Started

### Prerequisites

- Node.js 18+ 
- PostgreSQL database
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
```bash
cp .env.example .env
```

Edit `.env` and add your:
- `DATABASE_URL` - PostgreSQL connection string
- `NEXTAUTH_URL` - Your app URL (e.g., http://localhost:3000)
- `NEXTAUTH_SECRET` - Generate a secret key
- `RESEND_API_KEY` - Resend API key for emails

3. Set up the database:
```bash
npm run db:generate
npm run db:push
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Project Structure

```
/app              - Next.js App Router pages and routes
/components/ui    - Reusable UI components (ShadCN)
/components/app   - Application-specific components
/lib              - Business logic and utilities
/server           - Server-side logic and API handlers
/hooks            - React hooks
/prisma           - Database schema and migrations
/docs             - Project documentation and specifications
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:generate` - Generate Prisma Client
- `npm run db:push` - Push schema changes to database
- `npm run db:migrate` - Run database migrations
- `npm run db:studio` - Open Prisma Studio

## Architecture

- All business logic in `/lib` and `/server` directories
- All UI components in `/components/ui` and `/components/app`
- Database schema in `/prisma/schema.prisma`
- Hooks in `/hooks`
- API routes under `/app/api/*`
- Use server actions when useful
- Use edge-friendly patterns where possible

