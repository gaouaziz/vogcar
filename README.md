# Nuxt client website starter

A Nuxt 4 website starter based on the Vogcar rental site. It includes a French-language marketing site, SEO and sitemap configuration, a vehicle catalogue, booking/contact forms, and optional Turso and Zoho integrations.

The pages and content currently describe Vogcar, car rental, and Casablanca. Replace the sample brand, copy, contact details, images, SEO metadata, and routes before using this starter for a client.

## Quick start

Requirements: Node.js 22 or later and pnpm 12 or later.

```sh
cd vogcar
pnpm install
cp .env.example .env.local
pnpm dev
```

Open `http://localhost:3000`.

## Configure a new client project

1. Rename the GitHub repository and update `vogcar/package.json`'s `name`.
2. Set the client site and media URLs and contact numbers in `.env.local`.
3. Replace Vogcar branding, copy, location and vehicle content in `vogcar/app/`.
4. Update page metadata, structured data, sitemap entries, and prerender routes in `vogcar/nuxt.config.ts` and `vogcar/app/pages/`.
5. Configure Zoho and Turso credentials if the booking and database features are needed. Keep secrets in deployment environment variables, never in Git.
6. Replace the sample images at the media URL or update the image references.
7. Run `pnpm lint`, `pnpm typecheck`, and `pnpm build` from `vogcar/` before deploying.

## Project commands

Run these from `vogcar/`:

```sh
pnpm dev
pnpm lint
pnpm typecheck
pnpm build
pnpm preview
```

See [`vogcar/README.md`](vogcar/README.md) for the environment variables and application details.
