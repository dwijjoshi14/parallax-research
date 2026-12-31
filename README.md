# Parallax Research Group

Independent research on markets, economics and technology, published as the Parallax Morning Brief. The archive in this repo currently holds three issues, from September 2026. Built with Next.js (App Router), TypeScript, Tailwind CSS v4 and Supabase, with MDX issues and Resend for the newsletter confirmation email.

## Live site

[![Parallax Research Group live homepage with the daily morning brief and email signup](docs/live-site.png)](https://www.parallaxresearchgroup.ca/)

**Open the live site:** https://www.parallaxresearchgroup.ca/

- **In production:** the site on Vercel, including the brief, archive, individual issue pages, contact page and the newsletter signup.
- **How to run locally:** see Running locally below. The site needs Supabase and Resend keys for the newsletter endpoints; the issue pages render without them.
- **My role:** Technical Lead, and a cofounder of the group. I built the site and run the technology coverage.

Story page: https://dwijjoshi14.github.io/#/work/parallax-research · Portfolio: https://dwijjoshi14.github.io/

## What the site does

- Publishes the Parallax Morning Brief on the home page and in the archive at `/archive`.
- Gives every brief its own page at `/archive/<slug>`, built from a plain MDX file with title, date and summary frontmatter.
- Collects subscribers through a double opt in flow: signup at `/api/subscribe`, confirmation at `/api/confirm`, and unsubscribe from a token at `/unsubscribe`.
- Stores subscribers in Supabase through a server only secret key, and sends the confirmation email through Resend.
- Shows cofounders and coverage areas on the about page and contact details on the contact page.

## Stack

- Next.js 16 (App Router, TypeScript)
- Tailwind CSS v4
- MDX issues via `next-mdx-remote/rsc`, parsed with `gray-matter`
- Supabase for subscribers, through a server only client
- Resend for the confirmation email
- Vercel for hosting
- Self hosted Inter (`@fontsource/inter`), so builds do not depend on reaching Google Fonts

## Running locally

```bash
npm install
```

Create a `.env.local` file in the repo root:

```
SUPABASE_URL=your_supabase_project_url
SUPABASE_SECRET_KEY=your_supabase_service_key
RESEND_API_KEY=your_resend_api_key
NEWSLETTER_FROM_EMAIL=Parallax Research Group <brief@your_verified_domain>
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Then start the dev server:

```bash
npm run dev
```

Visit `http://localhost:3000`. Keep the Supabase secret key and the Resend key on the server only; do not prefix them with `NEXT_PUBLIC_`.

To check a production build before deploying:

```bash
npm run build
npm run start
```

## Adding a new brief

1. Create a new file in `content/issues/`, for example `content/issues/2026-09-10-your-title.mdx`. The filename becomes the URL slug under `/archive/`.
2. Add frontmatter at the top:

   ```mdx
   ---
   title: "Your Issue Title"
   date: "2026-09-10"
   summary: "One sentence for the card and page description."
   ---

   Your issue body goes here. Markdown tables and headings work; the existing files in `content/issues/` are worked examples.
   ```

3. Save. The issue appears on the home page if it is the newest by `date`, appears in the Archive listing, and gets its own page at `/archive/<slug>` with reading time computed from word count.

## Deploying

### Vercel

1. Push this repo to GitHub.
2. Import it in Vercel. The Next.js preset is auto detected.
3. Add the five environment variables listed under Running locally. Set `NEXT_PUBLIC_SITE_URL` to `https://www.parallaxresearchgroup.ca`.
4. Deploy.

### Static export

GitHub Pages serves static files only, and the newsletter routes need a server, so use Vercel for the full site. If you only need a static preview, add `output: "export"` and `images: { unoptimized: true }` to `next.config.ts`, run `npm run build`, and serve the `out/` folder.

## Current state

- **Logo mark** (`components/Logo.tsx`): hand recreated as inline SVG from the brand identity boards in `public/brand/`. Swap in exported SVG or PNG files when they are ready; a `TODO(replace-logo)` comment marks the spot.
- **Cofounder photos** (`app/about/page.tsx`): the page uses monogram avatars. The third cofounder is listed as Stealth until that person is ready to be named.
- **Contact details**: the contact page and footer use the live group email and LinkedIn URL.
- **Newsletter**: the form is wired to Supabase and Resend with double opt in and token based unsubscribe.
- **Metadata URL** (`app/layout.tsx`): `SITE_URL` points at the deployed domain, `https://www.parallaxresearchgroup.ca`, so social preview images resolve. It previously pointed at a domain that does not resolve.

## Project structure

```
app/
  layout.tsx               Root layout: fonts, header, footer, default SEO
  page.tsx                  Home with the latest brief and newsletter form
  archive/page.tsx          Archive listing
  archive/[slug]/page.tsx   Individual issue page
  about/page.tsx            Mission, coverage areas and cofounders
  contact/page.tsx          Contact details and newsletter form
  newsletter/               Confirmation and confirmation error pages
  api/subscribe/route.ts    Newsletter signup, sends confirmation email
  api/confirm/route.ts      Confirms a subscriber from the emailed link
  unsubscribe/route.ts      Unsubscribe with a token
components/
  Header.tsx, Footer.tsx, Logo.tsx, NewsletterForm.tsx, BrandMotif.tsx
  IssueCard.tsx, ScrollReveal.tsx, ArticleBody.tsx
content/
  issues/*.mdx              Every brief issue lives here
  issues/README.md          Notes for writing issues
lib/
  issues.ts                 Server only: reads content/issues from disk
  subscribers.ts            Supabase subscriber records and tokens
  supabase.ts               Server only Supabase client using the secret key
  email.ts                  Resend confirmation and brief email
  types.ts                  Shared TypeScript types
  format.ts                 Date formatting helper
docs/
  live-site.png             Screenshot of the live homepage
public/
  brand/                    Source brand identity boards
```

## CAD model and simulation

Designed publication system, modelled as a daily brief reading stand. The portfolio CAD model is in [`cad/`](cad/): a parametric CadQuery assembly with 25 named parts and 49,086 triangles ([`parallax-research.glb`](cad/parallax-research.glb), [`parallax-research.step.gz`](cad/parallax-research.step.gz)), designed, modelled and validated against its intended extents of 305 x 230 x 208.47 mm.
