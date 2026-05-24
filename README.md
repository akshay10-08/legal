# AdvocateOS

Professional MVP for an Indian legal-tech infrastructure platform.

AdvocateOS facilitates verified discovery, scheduling, secure communication, document workflows, payment ledgers, notifications, and educational resources between users and independent advocates. It is not a law firm and does not provide legal advice.

## Stack

- Next.js 16 App Router, TypeScript, Tailwind CSS v4
- shadcn/ui, Framer Motion-ready UI layer, lucide icons
- Auth.js / NextAuth with credentials and Google provider wiring
- Prisma ORM with PostgreSQL schema
- TanStack Query, Zustand
- Razorpay-ready and Stripe-ready payment service layer
- UploadThing / S3-compatible document architecture
- Zod validation, route middleware, rate limiting, secure headers, audit-event helpers

## Product Modules

- Premium landing page
- Auth flows: login, registration, forgot/reset password, Google provider wiring, role-ready sessions
- User dashboard
- Advocate discovery with backend filtering and pagination contract
- Advocate profile page with verification, enrollment, fees, availability, tabs, booking
- Secure consultation workspace with chat, timer, notes, documents, payment meter
- Wallet, payment ledger, invoices/refund-ready architecture
- Advocate dashboard and onboarding flow
- Admin operations panel
- Document vault
- Legal resource system
- Notifications API
- Terms, privacy, and professional disclaimer pages

## Local Setup

```bash
cp .env.example .env
npm install
npm run dev
```

Use Node.js 20.9+ for Next.js. In this Codex workspace, commands were verified with the bundled Node runtime.

Demo credentials:

```text
user@advocate.local / password123
advocate@advocate.local / password123
admin@advocate.local / password123
```

## Database

The Prisma schema is in `prisma/schema.prisma`.

```bash
npm run prisma:generate
npm run prisma:migrate
```

Set `DATABASE_URL` to a PostgreSQL database before running migrations.

## Payment Providers

The payment service initializes Razorpay and Stripe lazily only when keys are present:

- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `STRIPE_SECRET_KEY`

The current MVP records ledger-ready payment objects and separates provider references, refunds, invoices, subscriptions, and escrow-ready states in the database schema.

## Legal Positioning

The platform:

- facilitates communication and infrastructure,
- connects users with independent verified advocates,
- does not provide legal advice,
- does not guarantee outcomes,
- does not employ advocates.

Review and localize all legal policies with qualified counsel before production launch.
