<!-- portfolio-language-guide -->
# TransportManager

**English** · [Deutsch](#deutsch) · [Français](#français)

Transport booking and operations for clients, drivers and administrators. · TypeScript

<details>
<summary>Deutsch</summary>

## Deutsch

Transportbuchung und Verwaltung für Kunden, Fahrer und Administratoren. · TypeScript

</details>

<details>
<summary>Français</summary>

## Français

Réservation et gestion du transport pour clients, chauffeurs et administrateurs. · TypeScript

</details>

---

# Transport Manager

A full-stack transport operations application with client, driver, and administration workflows.

## Application areas

- Trip search and passenger reservations
- Vehicle and trip management
- Driver dashboard, calendar, and scanner screens
- Client dashboard, reservation history, and profiles
- API and database modules for transport operations
- Capacitor-based Android application source

## Technology

- React, TypeScript, and Vite
- Node.js and Express
- PostgreSQL with Drizzle ORM
- Zod validation and TanStack Query
- Capacitor for Android

## Run locally

Requirements: Node.js, npm, and a PostgreSQL database.

```bash
git clone https://github.com/AhmedAmineBejaoui/TransportManager.git
cd TransportManager
npm ci
```

Create a local `.env` file from `.env.example`. Set your own database URL and required local secrets. Google OAuth variables are optional unless that sign-in flow is being used.

```bash
cp .env.example .env
```

Initialize the database and start the development server:

```bash
npm run db:push
npm run dev
```

Available project checks:

```bash
npm run check
npm run test
npm run build
```

Keep real credentials in your local environment or secret store. Do not commit populated `.env` files.

## Repository layout

- `client/` — customer and administration web application
- `driver-app/` and `android/` — driver/Android application sources
- `server/` — API, authentication, storage, and realtime services
- `shared/` — database and transport domain types

This is a portfolio application. Review its security settings and deployment configuration before handling real passenger or operational data.
