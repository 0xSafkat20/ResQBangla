# ResQBangla

**An early-stage admin foundation for coordinating disaster-response organizations across Bangladesh's districts.**

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)

> **Honest status:** Early scaffold, paused/in progress. What exists today is the administrative foundation — authentication, roles, users, organizations, districts, dashboard, profile, and audit pages — not a deployed relief platform. There are no production users, and no emergency-response operations run on this yet.

## The Problem

When floods or cyclones hit Bangladesh, relief comes from many organizations at once, district by district, coordinated largely through phone calls and social media. Without a shared registry of who operates where, effort duplicates in some areas and misses others.

ResQBangla explores the administrative backbone for that coordination: verified organizations, district coverage, role-based users, and an audit trail — the foundation a response platform would need before incident or relief workflows are added.

## What Exists Today

Admin area (`src/pages/admin`):

- Authentication and role management (`auth`, `roles`)
- User management and profiles (`users`, `profile`)
- Organization registry (`organizations`)
- District management (`districts`)
- Admin dashboard (`dashboard`)
- Audit log page (`audit`)

Supporting structure: reusable components (`src/components`), app context (`src/contexts`), data hooks with TanStack Query (`src/hooks`), shared libraries (`src/lib`), types (`src/types`), and form validation with React Hook Form + Zod.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite 5 |
| Routing | React Router DOM 7 |
| Styling | Tailwind CSS 3, Lucide icons |
| Data fetching | TanStack Query |
| Forms | React Hook Form + Zod |
| Backend | Supabase (`@supabase/supabase-js`) |

## Architecture

```mermaid
flowchart LR
    Admin[Administrator] --> UI[React admin UI<br/>React Router]
    UI --> Query[TanStack Query hooks]
    Query --> SB[Supabase<br/>auth + database]
    UI --> Pages[Dashboard · Users · Roles<br/>Organizations · Districts · Audit]
```

## Getting Started

```bash
git clone https://github.com/0xSafkat20/ResQBangla.git
cd ResQBangla
npm install
npm run dev
```

Configure your own Supabase project credentials in a local `.env` file (see `src/lib` for the variables the client expects) before signing in. Then open the URL Vite prints.

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Type-check with TypeScript |

## Testing

No automated test suite or CI workflow is configured in this repository yet.

## Current Status

- ✅ Admin scaffold: auth, roles, users, organizations, districts, dashboard, audit
- 🚧 Paused/in progress: incident reporting, relief requests, and public-facing pages are not built yet
- ℹ️ Portfolio project; not used in any real emergency response

## Roadmap

1. Incident/disaster event reporting by district.
2. Relief request and distribution tracking per organization.
3. Public district status pages.
4. Tests and CI (GitHub Actions).

---

Built by [Safkat Khan](https://github.com/0xSafkat20).
