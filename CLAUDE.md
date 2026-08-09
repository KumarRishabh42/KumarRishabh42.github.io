# CLAUDE.md — Personal Website

Context for building and iterating this site with Claude Code. Keep this file in the repo root so it loads automatically every session.

## What we're building
A minimal, single-page personal website in the style of karpathy.ai — **bio-and-work forward, not an academic CV**. The owner is a senior ML lead with a research/academic background, so the site should foreground current role and impact, with the research background as supporting credibility rather than a publications list.

## Owner details (fill these in)
- **Name:** Rishabh Kumar  *(confirm exact display name)*
- **Current title / org:** [e.g., "Senior ML Lead at ___"]
- **Location** (optional): [___]
- **Links to feature:** LinkedIn [url], GitHub [url], Google Scholar [url], email [___]; add X/Twitter or a blog if wanted.
- **3–5 "selected work" items:** [title + one-line description + link, each]

If any of these are missing, ask for them before finalizing content, and scaffold with clearly-marked placeholders in the meantime.

## Tech constraints (important)
- **Plain static site: HTML + CSS + a little vanilla JS. No framework, no bundler, no build step.** GitHub Pages serves the files directly.
- Structure: `index.html` + `styles.css` (+ optional `script.js`). Self-contained and lightweight.
- A CDN is fine for a web font and an icon set (e.g., Font Awesome / Academicons) — keep external dependencies minimal.
- Responsive and mobile-friendly, fast, accessible, semantic HTML.

## Aesthetic
- Minimal and clean: generous whitespace, restrained typography, one accent color. Reference the Jon Barron / Karpathy academic-personal-page lineage.
- Light theme by default; a light/dark toggle is a nice-to-have, not required.
- No heavy navigation or chrome — a photo, a short bio, selected work, and prominent links.
- Consult solid frontend-design principles for spacing, type scale, and color.

## Page layout
1. **Header** — name + one-line positioning (e.g., "Senior ML Lead at ___"), small photo, primary links.
2. **About** — 2–3 sentences on what they build and lead now plus focus areas, with a nod to the research background.
3. **Selected work** — a curated handful (shipped systems, teams/orgs led, notable talks, open source, or a few key papers). Ruthlessly curated. Each: title, one-line description, link.
4. **Writing / talks** *(optional)* — include only if relevant, otherwise omit.
5. **Footer** — email, copyright.

## Starting point
Scaffold fresh for full control (preferred). Alternatively, adapt `github.com/yuhui-zh15/Minimal-Academic-Website` as a base — strip the academic-specific sections and rename "Publications" → "Selected Work".

## Environment (already set up)
Git installed, Claude Code running in VS Code, repo `kumarrishabh.github.io` cloned. Preview locally with the Live Server extension or `python3 -m http.server 8000`.

## First task
Scaffold `index.html` + `styles.css` implementing the layout above, with placeholders for any owner details not yet provided. Then iterate on content and styling.

## Deploying (later)
- Push to `kumarrishabh.github.io`, then repo **Settings → Pages** → deploy from `main` at root. Live at `kumarrishabh.github.io`.
- Add a `CNAME` file in the repo root containing `kumarrishabh.com`, add the domain under Settings → Pages, and set DNS at the registrar (A/ALIAS records for the apex + a CNAME for `www`). Enable "Enforce HTTPS" once the certificate provisions.
