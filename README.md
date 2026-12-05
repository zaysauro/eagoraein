<div align="center">

# 📅 Agendaí

### Online booking for Brazilian service businesses: share a link, get booked.

Salons, clinics, studios and freelancers set up their services and hours, share `/agendar/your-slug`, and customers book in a few taps.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](tsconfig.json)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](prisma/schema.prisma)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](prisma)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

> **Pilot / development version, not ready for commercial use yet.** See [`DELIVERY_REPORT.md`](DELIVERY_REPORT.md) for evidence and open items.

</div>

---

## ✨ Features

- 🔗 **Public booking page:** every business gets `/agendar/your-slug`
- 🧑‍💼 **Team availability:** each professional manages their own schedule; the owner sees the whole team
- 🧾 **Services and hours** managed from a simple dashboard
- ✉️ **Team invites:** links expire in 48 hours and respect plan limits
- 💵 **In-person payments:** the owner can record payments received on site
- 🛡️ **Platform admin** (`/admin/platform`): view businesses, change plans, suspend/reactivate access and browse audit events
- 🇧🇷 **Built for Brazil:** BRL amounts stored as integer cents, `America/Sao_Paulo` time zone

## 📦 Plans (proposed)

| Plan | Monthly | Professionals | Services | Bookings/month |
|---|---:|---:|---:|---:|
| Individual | R$ 39.90 | 1 | 10 | 200 |
| Professional | R$ 79.90 | 3 | 30 | 1,000 |
| Team | R$ 149.90 | 10 | 100 | 5,000 |

Limits are enforced **in the database** by triggers that lock the organization during the check. Canceled bookings still count toward the creation quota. Signing up starts a 14-day trial on the Individual plan; an expired trial blocks new bookings at the database level. Subscription billing isn't integrated yet.

## 🚀 Run locally

Requires Node 22, PostgreSQL 16+ with `btree_gist`, and npm.

```sh
npm ci
cp .env.example .env
# Fill in DATABASE_URL, AUTH_SECRET and NEXT_PUBLIC_APP_URL.
npm run db:deploy
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f scripts/provision-role.sql
npm run dev
```

Generate the session secret with `openssl rand -base64 32`, and never use example values in production. Set `TZ=America/Sao_Paulo` in production; other Brazilian time zones still need explicit support.

Sign up your business at `/cadastro`, log in at `/login`, add services and hours in the dashboard, and share `/agendar/your-slug`.

### Commands

| Command | What it does |
|---|---|
| `npm run typecheck` | TypeScript |
| `npm run lint` | ESLint |
| `npm test` | unit + PostgreSQL tests (needs a separate DB whose name contains `agendai_test`) |
| `npm run build` / `npm start` | production build / server |
| `npm run db:seed` | only with `SEED_DEMO=true` and an explicit `SEED_PASSWORD`, on a demo database |

For DB tests, apply migrations and provision the role in `agendai_test` first. Tests create businesses flagged as test data and send no messages.

### Administration

- `/admin/settings`: business details, public link, plan status and team invites
- `/admin/platform`: restricted to user IDs in `PLATFORM_ADMIN_USER_IDS`. There's no default admin account or password: sign up, look up your user ID in the database and set it in the environment. Changing a plan doesn't create a paid subscription.

## 📚 Docs

[`ARCHITECTURE.md`](ARCHITECTURE.md) · [`SECURITY.md`](SECURITY.md) · [`TESTING.md`](TESTING.md) · [`DEPLOYMENT.md`](DEPLOYMENT.md) · [`ROADMAP.md`](ROADMAP.md)

## 🙏 Credits

Based on [NexCal](THIRD_PARTY_NOTICES.md) (MIT). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

<div align="center">

**Building for small businesses in Brazil? ⭐ Star Agendaí to follow the road to launch.**

</div>
