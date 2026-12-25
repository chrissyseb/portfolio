# Christine F.S — Portfolio

Live site: **https://chrissyseb.vercel.app/** · CV: [`Christine-Sebastian-CV.pdf`](Christine-Sebastian-CV.pdf)

A single-page, dependency-free portfolio for Christine Sebastian (Chrissy) — founder of Thinking Hack Education and Thinking Hack Solutions, Singapore. It is plain HTML + CSS + a little vanilla JS: no build step, no tracking, no framework.

## What's in it

- **Hero** — what I do, where I am (Singapore, UTC+8), how to reach me.
- **Role tabs** — pick "Full-stack & AI", "Video & Content", "Writing & Research" or "Ops & Automation" and the exhibits reorder to the work that matters for that role.
- **Eight exhibits** — each with a receipt (the checked, verifiable fact behind the claim) and tags: live products (11 sites), courses, video (7 embedded samples + covers), copy, research, automation/ops, AI tooling, full-stack engineering.
- **Video samples** — 1080×1920 shorts embedded with posters: UGC ad, faceless docu short, reel edit, and two narrated documentary shorts.
- **Manifest** — what I can pick up on day one.
- **Closer** — rates, turnaround, working hours, and a "Download CV (PDF)" button.

## Files

```
index.html                   the whole site (inline CSS + JS)
Christine-Sebastian-CV.pdf   one-page CV (same PDF the site links to)
cv.html                      CV source (print to PDF with Chrome, A4, no margins)
media/                       videos + covers (MP4s are gitignored; source files live with the portfolio project)
```

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

The live copy is a Vercel static deployment of this folder:

```bash
vercel link --project chrissyseb
vercel deploy --prod
```

## Rebuild the CV

```bash
google-chrome --headless=new --no-pdf-header-footer \
  --print-to-pdf=Christine-Sebastian-CV.pdf file://$PWD/cv.html
```

## Contact

christinefrancessebastian@gmail.com · [GitHub](https://github.com/chrissyseb)
