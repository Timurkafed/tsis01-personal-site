# tsis01-personal-site

Personal website of **Timur Fedorov**, Information Systems student at KBTU (School of Information Technology and Engineering).
Made for *Software Engineering — TSIS #01*.

**Live:** https://timurfedorov.free.nf

## Features
- Three languages: English, Russian, Kazakh — switch on every section, choice remembered in the browser.
- Sections: about, education (KBTU, school, learning portfolio), work experience, projects, achievements and hobbies, future plans, skills, contacts with a privacy statement.
- Glassmorphism design: frosted glass panels over spheres; responsive from 360px phones to desktop.
- Accessibility: semantic HTML, alt texts, keyboard focus, skip link, reduced-motion support.
- No cookies, no trackers, no forms, no backend.

## Tech
Plain HTML, CSS and JavaScript in one file. Font: Inter (Google Fonts). Hosting: InfinityFree, HTTPS via the host's system-wide certificate.

## Run locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Deploy to InfinityFree
1. Open File Manager of the hosting account and go to `htdocs/`.
2. Upload `index.html`, `.htaccess` and the `img/` folder.
3. Open https://timurfedorov.free.nf and check all three languages.

## Repository map
| Path | What |
|---|---|
| `index.html` | the site (markup, styles, scripts, translations) |
| `img/timur.webp` | portrait |
| `.htaccess` | HTTP → HTTPS redirect |
| `docs/diagrams/` | Mermaid sources: sitemap, use cases, language-switch sequence, components |
| `AGENTS.md` | rules for AI coding agents |

## AI assistance
The site was built with an AI coding assistant (Claude Code) from my requirements, content and design choices. I reviewed the content, translations and every change. The full AI log is part of the course submission.

## License
Code: MIT, see `LICENSE`. The portrait and personal texts are not covered by the license and may not be reused.
