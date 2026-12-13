This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Android SMS Gateway Integration (`capcom6/android-sms-gateway`)

This project integrates Android SMS Gateway Cloud API (`https://api.sms-gate.app`) using JWT Bearer authentication (`POST /3rdparty/v1/auth/token` + `POST /3rdparty/v1/messages`).

### 1. Local Environment Setup
Copy `.env.example` keys into your local `.env.local` (never commit `.env` or `.env.local`) and fill in your Cloud Server credentials:
- `SMS_ENABLED="true"`
- `SMS_GATE_BASE_URL="https://api.sms-gate.app"`
- `SMS_GATE_USERNAME` and `SMS_GATE_PASSWORD` (from your Android SMS Gateway Cloud Server)
- `SMS_GATE_DEVICE_ID` (optional if you have multiple devices)
- `ADMIN_API_KEY` and `CRON_SECRET` (strong random secrets for protected test/cron endpoints)

### 2. Database Migration
Run the SQL migration in Supabase to create `SmsNotificationLog` and reminder tracking columns (`reminder24hSentAt`, `reminder1hSentAt`) on `Appointment`.

### 3. Endpoints
- `POST /api/sms/test` — Admin-protected test SMS endpoint (validates `+91XXXXXXXXXX`, rate-limited).
- `GET /api/v1/admin/sms-logs` — Admin-protected SMS notification logs (`?sync=true` polls gateway delivery status).
- `POST /api/v1/cron/reminders` — Protected by `CRON_SECRET` or Admin auth; dispatches due 24h and 1h reminders.
