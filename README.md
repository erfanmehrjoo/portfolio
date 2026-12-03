# Erfan Mehrjoo — Portfolio

A minimal, single-page personal portfolio. No frameworks, no build step, no external
dependencies — one HTML file, one photo, two PDF résumés. Light and dark themes,
responsive layout, and direct résumé downloads.

---

## About Me

I am **Erfan Mehrjoo**, a computer engineer based in Tehran, Iran, working across
software engineering, AI & automation, and computing systems.

- **M.Sc. candidate in Computer Architecture** at Islamic Azad University (IAU),
  focusing on CPU microarchitecture, memory systems, and parallel &
  high-performance computing.
- **B.Sc. in Computer Software Engineering**, IAU — GPA 18/20.
- Previously at **STRUMIX (Baspar Beton Iranian Houshmand)**, where I led AI adoption
  and workflow automation (12 employees trained, 5 automated workflows), administered
  corporate IT and network infrastructure for 15 users, and produced 136+ pieces of
  technical and industrial content.
- **Co-founder of ROOK Studios**, an independent creative and content-production venture.
- **Instructor** of two published beginner video courses (Python, Git) on YouTube,
  with a combined reach of 4,000+ learners.

I build web applications with Python and Django, and I am currently seeking software
engineering, AI/automation, and computing-systems roles, as well as research
opportunities in computer architecture.

**Contact:** e.mehrjoo.e@gmail.com ·
[GitHub](https://github.com/erfanmehrjoo) ·
[LinkedIn](https://www.linkedin.com/in/erfanmehrjoo) ·
[erfanmehrjoo.ir](https://erfanmehrjoo.ir)

---

## About This Project

This repository contains the source of my personal portfolio page. The design goal
was radical minimalism: a quiet white (or near-black) canvas, strong typographic
hierarchy, and nothing decorative.

### Features

- **Single-file site** — all markup and styles live in `index.html`; no JavaScript
  frameworks, no CDN, no build tooling.
- **Dark mode** — a small toggle in the top-right corner. The choice is persisted in
  `localStorage`; without a saved choice the page follows the operating system's
  `prefers-color-scheme`.
- **Responsive** — two-column project and résumé grids collapse to a single column
  on small screens.
- **Résumé downloads** — both PDFs ship inside the repository, so the download links
  work on any static host without extra configuration.
- **Accessible basics** — semantic landmarks, alt text, `color-scheme` support, and
  readable contrast in both themes.

### Repository Structure

```
.
├── index.html                          # the entire site (markup + styles + theme script)
├── assets/
│   └── profile.jpg                     # portrait used in the hero
├── resumes/
│   ├── Erfan_Mehrjoo_Resume_Industry.pdf   # 2-page industry résumé
│   └── Erfan_Mehrjoo_Academic_CV.pdf       # 2-page academic CV
└── README.md
```

### Sections on the Page

1. **Hero** — short introduction, current status, contact e-mail, portrait.
2. **Projects** — StudyBuddy, SCC Training Landing Page, Hacker News Clone, and the
   AI adoption & workflow-automation initiative.
3. **Teaching** — the two YouTube courses and ROOK Studios.
4. **Résumé** — download cards for the industry résumé and the academic CV.
5. **Contact CTA + footer** — e-mail and profile links.

### Featured Projects

| Project | Description | Link |
|---|---|---|
| StudyBuddy | Stack Overflow-inspired collaborative learning platform (Python, Django). B.Sc. capstone. | [GitHub](https://github.com/erfanmehrjoo/studubud) |
| SCC Training Landing Page | Information & registration platform for a Self-Compacting Concrete course; 4,000+ visits and registrations. | [Live](https://erfanmehrjoo.github.io/betonscc/) |
| Hacker News Clone | Full-stack news aggregator clone with submission, voting, and commenting (Django ORM). | [GitHub](https://github.com/erfanmehrjoo/hackernews) |

### Run Locally

No installation required. Either open `index.html` directly in a browser, or serve
the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

### Deploy

Any static host works — GitHub Pages, Netlify, Vercel, Cloudflare Pages, or plain
shared hosting:

1. Push this repository (or upload the folder contents) to your host.
2. Make sure `index.html` sits at the site root, with `assets/` and `resumes/`
   beside it.
3. Done. There is nothing to build and nothing to configure.

For **GitHub Pages**: repository *Settings → Pages → Deploy from a branch*, pick the
branch and the root folder.

---

## Résumés

- [Industry résumé (PDF)](resumes/Erfan_Mehrjoo_Resume_Industry.pdf) — for software
  engineering, AI & automation, and computing-systems roles.
- [Academic CV (PDF)](resumes/Erfan_Mehrjoo_Academic_CV.pdf) — for PhD and
  research-assistant applications in computer architecture.

---

© 2026 Erfan Mehrjoo. Content and photographs are personal; please do not reuse
them without permission.