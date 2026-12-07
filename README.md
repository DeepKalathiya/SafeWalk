# SafeWalk 🚶‍♂️🌙

**Campus safety routing for ASU Tempe — walking routes scored by how safe they are, not just how fast.**

🔗 **[Try it live → safe-walk-two.vercel.app](https://safe-walk-two.vercel.app)**

> ⏳ It's on free hosting, so the first load after it's been idle can take ~30 seconds to wake up. Hang tight.

---

## What it does

Most map apps route you the *fastest* way. SafeWalk routes you the *safest* way —
weighing community-reported hazards and night-time lighting, then scoring every
route from 0–100.

- 🗺️ **Safety-scored routes** — pick a start and destination, get a route scored 0–100
- ⚠️ **Community hazard reports** — anyone can flag a hazard (broken lighting, construction, etc.)
- ✅ **Trust-weighted verification** — reports are confirmed or de-weighted by other users, with no accounts required
- 🌙 **Night mode** — lighting-aware scoring penalizes poorly-lit stretches after dark
- 🔗 **Route sharing + safe-arrival** — share a route and confirm you got there

## How it's built

| Layer | Tech |
|-------|------|
| Frontend | React · Vite · Leaflet |
| Backend | FastAPI · SQLAlchemy 2.0 · Pydantic |
| Database | PostgreSQL (Supabase) · Alembic migrations |
| Routing | OpenRouteService |
| Hosting | Vercel (frontend) · Render (API) · Supabase (DB) |

### Architecture

```
┌──────────────┐      ┌─────────────────┐      ┌──────────────┐
│  React/Vite  │─────▶│   FastAPI API    │─────▶│  PostgreSQL  │
│   (Leaflet)  │◀─────│  scoring engine  │◀─────│  (Supabase)  │
└──────────────┘      └────────┬─────────┘      └──────────────┘
                               │
                               ▼
                      ┌─────────────────┐
                      │ OpenRouteService│
                      └─────────────────┘
```

A few decisions I'm proud of:
- **Pure-function scoring service** — route safety is computed by a side-effect-free
  scorer, which made it trivial to unit-test and reason about.
- **Anonymous trust layer** — hazard reports are deduplicated and verified by
  anonymous device IDs, so the community can self-correct without anyone signing up.
- **Lighting-aware scoring** — routes are densified into segments so poorly-lit
  stretches can be penalized individually at night.

## Engineering notes

- ✅ **128 passing automated tests**
- 🔒 Reviewed against the **OWASP FastAPI security checklist** before deploying
  (CORS hardening, per-IP rate limiting, security headers, a campus geofence,
  and mass-assignment protection)
- 🚀 Deployed across three cloud services with CI

## Source

The source lives in a private repo. **Happy to walk through the code or give access on request** — just reach out.

---

Built by [Deep Kalathiya](https://www.linkedin.com/in/deep-kalathiya-3a6930287/) ·
[Portfolio](https://deepkalathiya.github.io)
