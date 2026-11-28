<p align="center">
  <img src=".github/assets/readme-banner.webp" alt="bdau.fr: the B monogram logo on the site's dark navy background" width="100%">
</p>

<p align="center">
  <img alt="Node.js 22 | 24" src="https://img.shields.io/badge/Node.js-22%20%7C%2024-04041E?logo=nodedotjs&logoColor=white">
  <img alt="pnpm 10+" src="https://img.shields.io/badge/pnpm-10%2B-04041E?logo=pnpm&logoColor=white">
  <img alt="Vercel ISR" src="https://img.shields.io/badge/Vercel-ISR-04041E?logo=vercel&logoColor=white">
  <img alt="SvelteKit 2" src="https://img.shields.io/badge/SvelteKit-2-00DF94?logo=svelte&logoColor=white">
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind%20CSS-3-00DF94?logo=tailwindcss&logoColor=white">
  <img alt="Sanity 6" src="https://img.shields.io/badge/Sanity-6-00DF94?logo=sanity&logoColor=white">
  <img alt="GSAP 3" src="https://img.shields.io/badge/GSAP-3-00DF94?logo=greensock&logoColor=white">
</p>

# bdau.fr

Baptiste Dauphouy's personal portfolio, in English, French and Spanish. A SvelteKit site served with Vercel ISR, its projects and timeline edited in a Sanity Studio, and a scroll-driven timeline where a photo travels along an SVG path.

> [!TIP]
> Live at https://bdau.fr.

## Features

- **Three languages**: every page exists under `/en`, `/fr` and `/es`, and `/` redirects to the visitor's language. Resumes are per language too.
- **Scroll-driven timeline**: a pinned section where a photo follows an SVG path as you scroll, each entry placed on the path by its date. On mobile, a drawer shows the technologies and project members.
- **Projects and archives**: highlighted projects in an animated grid with badges, descriptions and links on hover, and older work on a separate archives page.
- **Live landing badges**: availability comes from the Sanity site settings, and the location is read from the public GitHub profile.
- **Resume spinner**: a rotating "Download my resume" link that serves the PDF in the current language.
- **Always fresh footer**: the "last updated" date is the last production deploy, read from the Vercel API.
- **SEO ready**: Open Graph and Twitter tags on every page, a sitemap, and Vercel Analytics.

## How it works

```mermaid
flowchart LR
  Browser -->|/en, /fr, /es| App["SvelteKit app<br/>(Vercel, ISR 60 s)"]
  App -->|GROQ| Sanity[("Sanity")]
  App -->|last deploy| VercelAPI[Vercel API]
  App -->|location| GitHubAPI[GitHub API]
  Studio["Sanity Studio"] -->|edits| Sanity
```

- **ISR instead of prerendering**: pages render on the server and Vercel caches them for 60 s, so a Sanity edit goes live within a minute without a redeploy or a webhook.
- **One loader, one transform**: a single layout loader fetches all content in parallel, and a transform layer picks the right locale out of `{ en, fr, es }` fields, so components never know the data comes from Sanity.
- **Two kinds of translation**: page copy is localized per field in Sanity, while UI labels are compiled by Paraglide from `messages/*.json` into typed message functions.
- **One animation clock**: Lenis smooth scrolling runs on the GSAP ticker and feeds `ScrollTrigger`, so the pinned timeline and the motion path stay in sync.

## Stack

| Layer     | Choice                                              |
| --------- | --------------------------------------------------- |
| Framework | SvelteKit 2, Svelte 4, TypeScript                   |
| UI        | Tailwind CSS 3, Outfit font                         |
| Motion    | GSAP 3 (`ScrollTrigger`, `MotionPathPlugin`), Lenis |
| Content   | Sanity 6 Studio, `@sanity/client`                   |
| i18n      | Paraglide (inlang)                                  |
| Hosting   | Vercel (`adapter-vercel`, ISR, Analytics)           |
| Tooling   | pnpm, Vite 5, ESLint, Prettier                      |

## Run it locally

You need Node.js 22 or 24 and pnpm.

```bash
git clone https://github.com/bdauphouy/bdau.fr.git
cd bdau.fr
pnpm install
cp .env.example .env
pnpm dev
```

Fill `.env` from `.env.example`: the Sanity project and dataset are the ones in `studio/sanity.config.ts`, and the Vercel variables can stay empty.

## Project structure

```
src/routes/          Localized pages, data loader with ISR, sitemap
src/lib/components/  Page sections (landing, projects, timeline, contact...)
src/lib/server/      Sanity client, GROQ queries, locale transform
src/lib/utils/       Vercel and GitHub API helpers
messages/            UI strings per locale (Paraglide source)
project.inlang/      Paraglide settings
static/              Favicon, OG image, timeline photo, resumes
studio/              Sanity Studio (own package.json)
```
