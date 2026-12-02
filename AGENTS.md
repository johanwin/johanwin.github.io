# Instructions for AI agents

Read this first, whichever model or tool you are. It is the single source of truth for how to work here. `CLAUDE.md` and `.gemini/settings.json` only point to it, so never put rules there.

**Project:** johnnguyen.net, the portfolio of John Nguyen, a senior front-end engineer who maintains it by hand. A static site: no database, no server code.

**Where things are:** the live site is `2026_site/`. Its workflows are in `.github/`. `2015_site/`, `2017_site/` and `2024_site/` are archives kept for reference and not deployed, so don't edit, upgrade or "fix" them. Paths below are relative to `2026_site/` unless they start with `.github/`.

| Read | Before |
|---|---|
| `src/data/*.ts` | Changing anything the site says |
| `src/styles/global.css` (section comments) | Changing anything visible |
| The comment at the top of a component | Editing that component |
| `astro.config.mjs` | Changing URLs, redirects or the sitemap |
| `.github/workflows/` | Changing how the site is checked or published |
| `README.md` | An overview. Parts are out of date (it still mentions Framer Motion), so trust the code when they differ |

## Principles, in order

When two conflict, the earlier one wins.

1. **True.** Never invent facts about John, his employers or their products.
2. **Accessible.** WCAG 2.2 AA. Works by keyboard, at 320px wide, and with motion off. Content is readable without JavaScript.
3. **Private.** Analytics is the only tracker, and it respects the footer switch. Add no others.
4. **Fast and findable.** Static HTML first. Crawlers and archivers can reach every page and screenshot.
5. **Maintainable without AI.** A person can change text, a project or a colour by editing one obvious file.
6. **Small.** Prefer HTML and CSS to JavaScript, the platform to a library, and deleting to adding.

## Commands

Run from `2026_site/`. CI uses Node 24; Astro 7 needs 22.23.4 or later.

```sh
npm install          # once, and when package.json changes
npm run dev          # preview at http://localhost:4321
npm run build        # type check + static build: must pass before you finish
npm run preview      # serve the build
npm run lighthouse   # quality gate; needs a server running (LH_BASE_URL to change it)
npm run og           # rebuild social cards and the touch icon (needs Chrome)
npm run resume       # rebuild public/resume.pdf from design/resume/resume.html (needs Chrome)
npm run smoke        # read-only check of the live site
```

Don't run `npm run deploy`. It publishes straight from the laptop, skips the PR checks, and replaces everything on `gh-pages`, including open PR previews.

## Workflow

1. **Small change** (a bug, text, styling one component): make it, then verify.
2. **Larger change** (a new page, data field, dependency or interaction): describe the plan and get John's approval before building.
3. **Verify.** `npm run build` must pass. For visible changes, also look at the page at 320, 768, 1024 and 1440px, with Reduce motion on, and using only the keyboard. For changes to layout, scripts or images, run Lighthouse. Its thresholds are in `scripts/lighthouse-ci.mjs`: accessibility, SEO and agentic browsing must be 100.
4. **Keep the docs true.** If behaviour or a rule changes, update its comment, `README.md` or this file in the same change.
5. **Report honestly.** Say what you tested, what you didn't, and what you left undone. A search match is not proof: read the code around it before reporting a problem. Remove test content, and stop servers you started.

**Git:** work on a branch and open a PR into `master`. Check that the branch's last PR is still open before pushing to it; a merged PR can't take new commits. Stage files by name, and leave out `.DS_Store` and local tool settings. Merging to `master` publishes the site, so John does the merging.

Ask John before: committing, pushing, merging, deploying, adding a dependency, deleting content or images, or sending anything to an outside service.

## Code standards

- **Stack:** Astro (static), TypeScript (strict), Tailwind v4, React only for islands. No Framer Motion: animation is CSS.
- **Components:** PascalCase, one job each. `.astro` by default, in `src/components/sections/` (page sections) or `hud/` (shared pieces). Use React in `islands/` only for real interactivity, and hydrate late (`client:visible` or `client:idle`). `ui/` holds shadcn/ui parts and `AbbrText`.
- **Styling:** Tailwind utilities in the markup. Styles for one component go in its `<style>` block. Shared patterns (`.wipe`, `.crt`, `.hud-switch`, `hazard-stripes`) and tokens live in `global.css`. Don't override a shared class from inside one component: extend the shared one.
- **Look:** Bauhaus grid × Designers Republic HUD. One dark theme, square corners, JetBrains Mono and Archivo, stepped (`steps()`) motion. Colours come from tokens, and each section band re-scopes them.
- **Data:** personal content lives in `src/data/`: `site.ts`, `projects.ts`, `experience.ts`, `skills.ts`. Derive, don't duplicate: years active, © year, sitemap images, `llms.txt` and social cards come from there.
- **Dates:** use `yearIn()` from `src/lib/time.ts` (Chicago time), never `new Date().getFullYear()`. Years active count from 2001, rounded down to the decade (20+, then 30+ in 2031).
- **Links:** internal paths go through `withBase()`, or PR previews break.
- **Scripts:** pages swap without reloading (`<ClientRouter />`). Initialise on `astro:page-load`, don't bind twice, and clean up.
- **Comments** explain why, in plain words. **Names** are full words.
- **Writing on the site:** plain and short.

## Projects and images

- Six projects at most, five images each. The Capital One and Allstate sets are final: don't suggest replacing them.
- Images are `public/images/projects/<slug>-<n>.webp`, in slideshow order. Their alt text, width and height are in `projects.ts`, so rename files and update that list in the same change.
- The slideshow frame is 16:10, so tall captures shrink until the text is unreadable. Crop them toward landscape. Don't AI-upscale small text: it invents letters.
- The first image is also the homepage card and the social card. Run `npm run og` after changing it.
- Slides after the first load from `data-src`. Keep the `<noscript>` copies and sitemap entries so crawlers can find them.
- Renamed or removed pages get an entry in `redirects` in `astro.config.mjs`.
- Client screenshots belong to their owners. Don't add personal data or anything John hasn't supplied.

## Accessibility rules

- One `<h1>` per page, and headings in order. Every image has `alt` (empty if decorative).
- Decorative HUD text and glyphs have `aria-hidden="true"`. Never put a link or button inside an `aria-hidden` element.
- Abbreviations go through `AbbrText`, with expansions in `src/lib/abbr.ts`.
- Links that open a new tab have `rel="noopener"` and hidden text "(opens in new tab)". An `aria-label` starts with the visible words.
- Touch targets are at least 44px tall. Focus is always visible.
- Anything that moves by itself stops when `<html data-motion="off">`, and slideshows keep a pause button. The resting state must look finished. Scripts read `src/lib/motion.ts`.
- Short labels shouldn't leave a lone word on a line or split a name: join the words with non-breaking spaces where they're displayed, not in the data.

## Analytics

- The only tracker is Google Analytics, in `Analytics.astro`. It runs only in production builds at the site root, never in dev or PR previews.
- Keep the footer disclaimer and switch. Default: on, except for Global Privacy Control, European time zones or an unknown time zone. While off, nothing is queued or requested.
- Name new controls with `data-track="stable_name"`.
- Testing a local production build can send real hits. Use a stand-in script and ID in the copy you test.

## Publishing

- A push to `master` that touches `2026_site/` builds, publishes to `gh-pages` and smoke-tests the live site. It also rebuilds every Jan 1.
- "Build & type-check" and "Lighthouse" are required on every PR. Previews are public, at `johnnguyen.net/pr-preview/pr-<number>/`.
- Never edit `gh-pages` by hand. Don't change `public/CNAME`, the Pages settings or DNS without asking. Keep the domain-verification TXT record.

## Known traps

- **Page swaps replace `<html>` attributes.** Restore your own on `astro:after-swap`, as `BaseLayout.astro` does.
- **`<noscript>` is removed during page swaps**, which is why the image fallbacks cost nothing there.
- **Shared storage:** PR previews and the live site have the same origin, so `localStorage` settings carry over.
- **Scoped styles** in `.astro` files don't reach inside React components. Use Tailwind or `global.css`.
- **ChannelFx:** the effect layers in `ProjectCard.tsx` and `channel-show.ts` must match, or hydration breaks.
- **Sitemap types:** `SitemapItem` has no `img` field, though the writer supports it. Keep the `Object.assign` in `astro.config.mjs`.
- **TypeScript stays below 7** until `@astrojs/check` supports it.
- **Test on `astro preview`**, not `python -m http.server`: without compression Lighthouse scores drop, and page swaps have stalled on it.
- **One dev server:** `astro dev` refuses to start a second. Use the one already running.
- **Browser panes** can capture a page mid-animation as black. Confirm before calling it broken.
- **zsh** errors on unmatched globs such as `--include=*.ts`. Quote them.
