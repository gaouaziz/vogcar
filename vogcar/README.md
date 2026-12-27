# Nuxt client website starter

This Nuxt 4 application is the source for the example marketing site. It currently contains Vogcar's car-rental pages and integrations; replace client-specific content before reusing it.

## Setup

Use Node.js 22 or later and pnpm 12 or later.

```sh
pnpm install
cp .env.example .env.local
pnpm dev
```

The development server runs at `http://localhost:3000`.

## Environment variables

Copy `.env.example` to `.env.local` and set values for the new site. `.env.local` is ignored by Git and loaded by `nuxt.config.ts`.

| Variable | Purpose |
| --- | --- |
| `SITE_URL` | Canonical public URL used by sitemap generation. |
| `NUXT_PUBLIC_SITE_URL` | Public canonical URL used by page metadata. |
| `NUXT_PUBLIC_MEDIA_URL` | Base URL for images, including the `/images` directory. |
| `NUXT_PUBLIC_LOGO_PATH` | Logo path relative to the media URL, such as `/images/logo.png`. |
| `NUXT_PUBLIC_WHATSAPP_NUMBER` | WhatsApp number in international digits, without `+`. |
| `NUXT_PUBLIC_TEXT_NUMBER` | Human-readable contact number. |
| `NUXT_ZOHO_USER`, `NUXT_ZOHO_PASS` | Zoho SMTP account used for booking email. |
| `NUXT_TURSO_DATABASE_URL`, `NUXT_TURSO_AUTH_TOKEN` | Turso connection used in production. |

Zoho and Turso are optional for local development. The app uses a local SQLite database outside production. Add production secrets through the hosting provider's environment settings.

## Scripts

```sh
pnpm dev        # Start the development server
pnpm lint       # Run ESLint
pnpm typecheck  # Run Nuxt type checking
pnpm build      # Build for production
pnpm preview    # Preview the production build
```

## Adapting the example site

- Change the site identity, contact information, copy, images, and structured data in `app/`.
- Change routes and sitemap entries in `nuxt.config.ts`.
- Update the package name in `package.json` when creating a client project.
- Review `server/api/` and `server/utils/db.js` to retain only integrations the client needs.

The repository root README has the full client-project checklist.
