<div align="center">

# 😴 Sleepy-beds

**Make [Beds24](https://beds24.com) easy to use from a modern stack.**

Open-source SDKs and integrations for the Beds24 PMS / channel manager —
typed, tested, and built for Next.js, React, WordPress, LINE, and webhook automation.

[![CI](https://github.com/Sleepy-beds/beds24-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Sleepy-beds/beds24-platform/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Sleepy-beds/beds24-platform/blob/main/LICENSE)

</div>

---

Beds24 is a powerful property-management system, but its API isn't the friendliest to
build on. **Sleepy-beds** fixes that: a small, dependency-free **core SDK** with everything
else — payments, email, LINE notifications, framework helpers — layered cleanly on top.

Built and dogfooded by an actual guesthouse operator. 🏠

## Projects

| Project | What it is |
| ------- | ---------- |
| **[beds24-platform](https://github.com/Sleepy-beds/beds24-platform)** | The monorepo. Start here. |
| └ `beds24-sdk` | Typed, zero-dependency Beds24 API v2 client with structured errors. |
| └ `beds24-booking-sdk` | All-in-one booking flow (Beds24 + Stripe + Resend). |
| └ `beds24-line` | LINE notifications for booking events — new booking, cancellation, check-in reminders. |

## Quick taste

```ts
import { Beds24Client } from "@sleepy-beds/beds24-sdk";

const client = new Beds24Client({ refreshToken: process.env.BEDS24_REFRESH_TOKEN });
const bookings = await client.getBookings({ arrivalFrom: "2026-06-01" });
```

```ts
import { Beds24LineNotifier } from "@sleepy-beds/beds24-line";

const line = new Beds24LineNotifier({ channelAccessToken, to: groupId });
await line.notify({ event: "booking_created", booking });
// → 🎉 新規予約が入りました …
```

## Who it's for

- Developers integrating Beds24 into **Next.js / React / WordPress** sites
- **Small inns, guesthouses, and minpaku** (民泊) who want booking pings in their **LINE** group
- Anyone automating reservations, availability sync, or webhook workflows

## Roadmap

- [x] `beds24-sdk` — pure core + structured errors + tests + CI
- [x] `beds24-line` — LINE booking notifications
- [ ] `beds24-nextjs` — route handlers & template
- [ ] Docs site
- [ ] Runnable examples (Next.js / React / LINE bot)
- [ ] `beds24-wordpress` plugin

## Contributing

Issues and PRs are welcome on [beds24-platform](https://github.com/Sleepy-beds/beds24-platform).
Everything here is **MIT licensed**.

---

<div align="center">
<sub>Not affiliated with Beds24. "Beds24" is a trademark of its respective owner.</sub>
</div>
