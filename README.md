# PulseCheck — Day 1

A Next.js + TypeScript website/API uptime monitor foundation.

## Features
- Add and remove HTTP/HTTPS endpoint monitors.
- Manually check a single endpoint or all endpoints.
- Display HTTP result, response time and last checked time.
- Responsive monitoring dashboard.
- Server-side check route with DNS pre-validation, private/reserved IP checks, standard-port restrictions, redirect blocking and an 8-second timeout.

## Run locally
Requires Node.js 20.9+.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Known limitations
- Monitor records are currently held in browser memory and reset on refresh.
- Checks are manual. Scheduled jobs, incident history, alerts, user accounts and persistence are not implemented yet.
- DNS pre-validation followed by a normal fetch is not sufficient as the only production SSRF defence. Before public production use, add DNS pinning/egress controls, rate limiting, quotas, abuse monitoring and security tests.
- Only monitor systems you own or are authorised to test.

## Next milestones
1. Persistent database and check history.
2. Authentication and ownership boundaries.
3. Scheduled checks and incident detection.
4. Email/webhook alerts.
5. Uptime charts and team workspaces.