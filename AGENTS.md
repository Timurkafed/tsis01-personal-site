# AGENTS.md

Instructions for AI coding agents working on this repository.

## Scope
- A single-page personal website of Timur Fedorov (Information Systems student, KBTU) for the course Software Engineering, TSIS #01.
- Content must be truthful. Do not invent achievements, grades, numbers, employers or project features. If a fact is unknown, ask the owner.
- Do not publish private data: phone number, home address, grades, documents, passwords.

## Structure
- `index.html` — the whole site: markup, inline CSS and inline JavaScript.
- `img/timur.webp` — the owner's portrait (not covered by the code license).
- `.htaccess` — HTTP → HTTPS redirect for InfinityFree hosting.
- `docs/diagrams/*.mmd` — Mermaid sources of the sitemap and UML diagrams.

## Conventions
- Every visible text lives in the `T` dictionary in `index.html` with three keys: `en`, `ru`, `kz`. Add a new text to all three languages at once; never leave one untranslated.
- Elements get their text through `data-i` (plain text), `data-ih` (trusted markup from `T` only) or `data-ia` (alt text). Lists are rendered in `setLang()`.
- Escape any value inserted into HTML with `esc()`.
- No build step, no frameworks, no external scripts. The only external resource is the Google Fonts stylesheet for Inter.
- Keep accessibility: semantic sections, `aria-label` on icon-only links, alt text, visible focus, `prefers-reduced-motion` support, 44px touch targets.
- Keep layouts working at 390px width without horizontal scrolling.

## Commands
- Run locally: open `index.html` in a browser, or `python3 -m http.server` in the repo root and open http://localhost:8000.
- Deploy: upload `index.html`, `.htaccess` and `img/` into `htdocs/` on InfinityFree (File Manager or FTP).

## Acceptance criteria for any change
- No console errors in all three languages.
- `document.documentElement.scrollWidth` equals the viewport width at 390px and 1440px.
- `<html lang>` and `document.title` change with the language.
- All links open the right pages; no broken assets on the deployed site.
