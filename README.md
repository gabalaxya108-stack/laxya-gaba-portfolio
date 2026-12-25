# Laxya Gaba — Portfolio

Personal portfolio website for **Laxya Gaba**, aspiring AI engineer and 3× Microsoft Azure
certified B.E. CSE (AI) undergraduate at Chandigarh University, Mohali.

**Live site:** https://laxya-portfolio.vercel.app/

The site is built to be shared with recruiters: it presents my summary, skills, featured
projects (ALLOY and CREST), certifications, achievements, education, and a printable
resume page — all in a fast, dependency-free static site.

## Highlights

- **Zero dependencies** — no frameworks, no CDN assets, no build step. Just HTML, CSS and vanilla JavaScript.
- **Recruiter-ready** — clear hero, proof stats, project cards with source links, certifications, and a one-click email CTA.
- **Accessible** — semantic HTML, skip link, visible focus states, ARIA labels, keyboard-friendly mobile menu, and `prefers-reduced-motion` support.
- **SEO-ready** — meta description, Open Graph and Twitter cards, canonical URL, JSON-LD `Person` schema, `robots.txt` and `sitemap.xml`.
- **Responsive** — fluid layout from mobile to desktop with scroll-reveal animations and a sticky navigation bar.
- **Printable resume** — `resume.html` renders as a clean one-page resume with print styles (Print / Save as PDF).

## Tech Stack

| Layer   | Technology                          |
| ------- | ----------------------------------- |
| Markup  | HTML5 (semantic)                    |
| Styling | CSS3 (custom properties, grid/flex) |
| Logic   | Vanilla JavaScript (ES6, no libs)   |
| Hosting | Vercel (static)                     |
| VCS     | Git + GitHub                        |

## Project Structure

```text
laxya-gaba-portfolio/
├── index.html              # Main portfolio page
├── resume.html             # Printable resume page
├── assets/
│   ├── css/
│   │   └── styles.css      # Design system & responsive layout
│   ├── js/
│   │   └── main.js         # Nav, scroll reveal, project filter, copy-email
│   └── favicon.svg         # LG monogram favicon
├── site.webmanifest        # PWA manifest
├── robots.txt              # Crawler rules
├── sitemap.xml             # Sitemap for search engines
├── vercel.json             # Clean URLs, security & cache headers
├── .gitignore
└── README.md
```

## Local Development

No build step or package installation is required. Serve the folder with any static
file server, for example Python's built-in one:

```bash
git clone https://github.com/gabalaxya108-stack/laxya-gaba-portfolio.git
cd laxya-gaba-portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Deployment

The site is deployed on **Vercel** as a static project:

1. Push changes to the GitHub repository.
2. Vercel automatically builds (no build command needed) and deploys the static files.
3. `vercel.json` enables clean URLs (e.g. `/resume` instead of `/resume.html`) and sets
   security headers (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`,
   `Permissions-Policy`) plus long-lived cache headers for static assets.

Production URL: https://laxya-portfolio.vercel.app/

## Featured Projects

- **[ALLOY](https://github.com/gabalaxya108-stack/ALLOY_marketplace)** — AI content creator
  marketplace (React, Supabase, PostgreSQL, Groq LLaMA-3).
- **[CREST](https://github.com/kshitijsingh1-tech/CREST)** — AI complaint resolution and
  escalation system for Union Bank of India; IDEA 2.0 semi-finalist.
- **[ParakhAi](https://github.com/gabalaxya108-stack/ParakhAi)** — AI-assisted package compliance inspection.
- **[AI Resume Analyzer](https://github.com/gabalaxya108-stack/AI-resume-analyzer)** — AI-powered resume analysis.
- **[NeuroVision AI](https://github.com/gabalaxya108-stack/NEUROVISION-AI)** — brain tumor image classification from MRI scans.

## Contact

- **Email:** gabalaxya002@gmail.com
- **LinkedIn:** https://linkedin.com/in/laxya-gaba-36b570376
- **GitHub:** https://github.com/gabalaxya108-stack
- **LeetCode:** https://leetcode.com/u/gabalaxya/
- **Codeforces:** https://codeforces.com/profile/laxyagaba
- **byteXL:** https://app.bytexl.ai/@laxyagaba

I'm currently seeking **AI/ML engineering internship opportunities** — feel free to reach out.
