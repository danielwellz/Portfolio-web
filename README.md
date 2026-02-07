# Danial Hendi Portfolio

Production-ready personal portfolio for a senior backend-heavy full-stack / platform engineer.

## What this site communicates

- Senior-level platform and backend ownership
- Reliability-first engineering (workers, observability, CI gates, deployment assets)
- AI/RAG implementation with disciplined system design
- Credible case-study storytelling for experienced hiring managers

## Stack

- Next.js (App Router)
- TypeScript
- Tailwind CSS v4
- Static export (`output: export`) for Vercel, Netlify, or any static host

## Project structure

```text
src/
  app/
    case-studies/[slug]/
      page.tsx
      not-found.tsx
    globals.css
    layout.tsx
    page.tsx
    robots.ts
    sitemap.ts
  components/
    architecture-flow.tsx
    case-study-card.tsx
    contact-list.tsx
    experience-timeline.tsx
    section-heading.tsx
    section.tsx
    site-header.tsx
    skill-matrix.tsx
  lib/
    site-data.ts
    types.ts
```

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Quality checks

```bash
npm run typecheck
npm run lint
npm run build
```

## Run production build locally

```bash
npm run build
npm start
```

This serves the exported static output from `out/`.

## Deployment

### Vercel

- Import the repo in Vercel.
- Build command: `npm run build`
- Output directory: `out`

### Netlify

- Build command: `npm run build`
- Publish directory: `out`

### Any static hosting

- Run `npm run build`
- Upload the generated `out/` directory

## Configuration

Set `NEXT_PUBLIC_SITE_URL` to your deployed domain for canonical URLs, sitemap, and robots metadata.

Example:

```bash
NEXT_PUBLIC_SITE_URL=https://your-domain.com
```

## Content updates

Edit `src/lib/site-data.ts` to update:

- positioning and hero copy
- case studies and architecture details
- skills and experience
- contact links

## Resume asset

The resume download links point to `public/Danial-Hendi-Resume.pdf`.

To replace it with a newer file, keep the same filename/path:

```bash
cp /path/to/your-latest-resume.pdf public/Danial-Hendi-Resume.pdf
```
