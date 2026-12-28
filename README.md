# AritakeLAB.github.io

Personal website and portfolio of Yuki Aritake (有竹 祐樹).

> **Game Developer & VR/HCI Researcher**  
> Creating the experience of becoming a bird through VR and wind.

## Pages

- [Home](https://aritakelab.github.io/) — compact link hub for portfolio, projects, research profiles, creative platforms and social accounts.
- [Projects](https://aritakelab.github.io/projects/) — research and game project archive.
- [Full Portfolio](https://aritakelab.github.io/portfolio/) — complete profile, publications, presentations, exhibitions, awards, media, qualifications and services.

The Home page intentionally remains a link hub. It does not contain a large achievements or highlights section. Existing destinations (ORCID, GitHub, Google Scholar, LinkedIn, itch.io, Steam, note, X, Instagram, Discord, Facebook, YouTube, TikTok, Threads and Bluesky) are retained; ViViViT is also linked.

## Content management

The website is static HTML/CSS/JavaScript and uses JSON as its content source. You can update information without editing page layout:

| Content | Data file |
|---|---|
| Game and research project cards | `projects/projects.json` |
| Profile, biography, education, publications, presentations, exhibitions, awards, media, qualifications and services | `portfolio/portfolio.json` |
| Shared visual design for Projects and Full Portfolio | `assets/css/site.css` |

The top-level `index.html` is intentionally a small hand-maintained link hub. Update its role and affiliation text when those change, but keep its contact and external-link sections intact.

To add or update a project, edit `projects/projects.json`. Each project should have a unique `id`, `title` and `category` (`research` or `game`). Optional fields include `year`, `image`, `imageAlt`, `team`, `role`, `tags`, `description` (`ja` / `en`), `highlights`, and `links`.

To add a new presentation, exhibition, award, media feature, qualification or service, edit the corresponding array in `portfolio/portfolio.json`. Keep dates explicit when known; use a note such as `開催日記載なし` rather than guessing a date. Links are optional. The selected highlights in the full portfolio prioritize SIGGRAPH Asia, Game Creators Koshien and BitSummit. Game Pit Tokyo remains in the detailed awards and event records, not among the primary highlights.

Place project images in `assets/projects/`. Keep the repository’s existing `assets/projects/` image files. Recommended ratio is 16:9. Missing images display a placeholder.

## Local preview

From the repository root:

```bash
python -m http.server 8000
```

Then open:

- `http://localhost:8000/`
- `http://localhost:8000/projects/`
- `http://localhost:8000/portfolio/`

Do not open the Projects or Full Portfolio HTML files directly with `file://`; those pages load their JSON data using `fetch()`.

## Deployment

Publish from the repository root using GitHub Pages. Changes are reflected after the next Pages deployment.

Built with HTML, CSS, JavaScript, JSON and Font Awesome (CDN).

## Contact

- Email: [aritakelab@gmail.com](mailto:aritakelab@gmail.com)
- GitHub: [AritakeLAB](https://github.com/AritakeLAB)
- ORCID: [0009-0004-9907-0558](https://orcid.org/0009-0004-9907-0558)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=FNjxO9kAAAAJ)

© 2026 Yuki Aritake
