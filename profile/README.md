# Digisolut

**Restaurant-as-a-Service platform** — one mother backoffice (`digisolut.com`) drives a fleet of branded child sites, each running on its own subdomain.

Restaurateurs sign up, pick a template, and immediately get a public-facing site (menu, reservations, gallery, contact, reviews, multi-language) that they manage from a single shared admin. All writes (bookings / leads / settings / content / menu) land in the mother database; child sites are pure render layers driven by a 5-second command-pull loop.

## Production fleet

| Repo | Type | Live | Brand / Theme |
|---|---|---|---|
| [`digisolut`](https://github.com/Digisolut/digisolut) | Mother | [digisolut.com](https://digisolut.com) | Owner backoffice + public site + sync orchestrator |
| [`template-298`](https://github.com/Digisolut/template-298) | Child | [template-298.digisolut.com](https://template-298.digisolut.com) | Maison Buffet — Chinese buffet, warm beige + Cormorant Garamond |
| [`template-299`](https://github.com/Digisolut/template-299) | Child | [template-299.digisolut.com](https://template-299.digisolut.com) | Just Falafel — street-food / fast-casual |
| [`template-499`](https://github.com/Digisolut/template-499) | Child | [template-499.digisolut.com](https://template-499.digisolut.com) | Tastygo — generic French restaurant template |
| [`template-500`](https://github.com/Digisolut/template-500) | Child | [template-500.digisolut.com](https://template-500.digisolut.com) | Goma — Mediterranean/Italian, dark editorial style |
| [`template-501`](https://github.com/Digisolut/template-501) | Child | [template-501.digisolut.com](https://template-501.digisolut.com) | RAKU — Japanese buffet, dark zen + brush calligraphy |

## Architecture at a glance

```
     ┌─────────────────────── digisolut.com (mother) ────────────────────┐
     │  Nuxt 3 + Prisma + Postgres (resto)                                │
     │  /admin   — super-admin: sites, owners, audit, bookings, leads     │
     │  /owner   — restaurateur: per-site dashboards + settings           │
     │  /api/public/* — guest endpoints (book, contact, menu, reviews)    │
     │  digisolu-sync-worker — BullMQ → PUSH commands to children         │
     └────────────────┬──────────┬──────────┬──────────┬──────────┬──────┘
                      │          │          │          │          │
                  poll /5s    poll /5s    poll /5s   poll /5s   poll /5s
                      │          │          │          │          │
                ┌─────▼──┐  ┌────▼───┐  ┌───▼────┐  ┌──▼────┐  ┌──▼────┐
                │ 298    │  │ 299    │  │ 499    │  │ 500   │  │ 501   │
                │ render │  │ render │  │ render │  │render │  │render │
                └────────┘  └────────┘  └────────┘  └───────┘  └───────┘
                  client → POST → digisolut.com/api/public/*  (booking, contact, …)
```

## Stack

- **Frontend**: Nuxt 3 / Vue 3 / TypeScript / Tailwind CSS, 5 locales (fr · en · zh · it · es), CSP nonce
- **Backend**: Nuxt server routes (Nitro) / Prisma / PostgreSQL 17 / Redis (rate-limit + BullMQ)
- **Hosting**: OVH VPS (Debian 13) / nginx (HTTP/2 + Brotli) / PM2 / Let's Encrypt
- **Auth**: JWT (httpOnly cookies, `__Host-` prefix, `.digisolut.com` cookie domain)
- **CI/CD**: GitHub Actions (CI build + Vitest + auto-SSH-deploy on `main`)

## Conventions

- All commands run as the `pc` user on the production server (never `root`)
- Mother ↔ child traffic always goes through the public domain (no `localhost` shortcuts)
- Children are stateless render layers — every write must reach the mother
- New child template = clone `template-499` (cleanest baseline) and re-skin

## Status

All 6 production sites are live, CI/CD is push-to-deploy on `main`, full migration to OVH happened **2026-05-05**.

For internal architecture deep-dives see [`Digisolut/docs`](https://github.com/Digisolut/docs).
