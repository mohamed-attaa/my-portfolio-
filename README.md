# Portfolio - Mohamed Atta

**[Live demo](https://mohamed-atta.vercel.app/)**

My personal portfolio: selected client work, a mobile apps section, a personal-projects section, and a CV download. Plain HTML, CSS and JavaScript - no build step, no framework.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Structure

- `index.html` - the page
- `assets/css/style.css` - styles
- `assets/js/main.js` - nav, scroll reveal, the floating WhatsApp button
- `assets/img/work/*.webp` - screenshots of the sites in Selected work and More projects
- `assets/img/apps/*.webp` - Google Play screenshots for the mobile apps
- `assets/cv/CV Mohamed Atta.pdf` - the CV the Download CV button serves
- `assets/img/photo.jpg`, `assets/img/og-image.jpg` - portrait and social preview

## Deploy

Hosted on Vercel; production builds from `main`. Any static host works: upload the folder contents to the web root.

If the site moves to another domain, update the absolute `og:image`, `og:url` and `twitter:image` URLs near the top of `index.html` (search for `vercel.app`).

## Claims on the page (keep them true)

- CodiCal is the React project. COREXION, HUBWAY, CHOAMX, Numeriqan, Albushra and NEUMATIC are HTML/CSS/JavaScript builds; the page says so.
- TopProz and Cyraphim are apps worked on as part of a team, not solo builds.
- Engineer Assistance, Platformm, Coffee Shop and Website Travel are personal projects and demos, not client work; they sit in the separate "More projects" group and the page copy says so.
- Codical: React developer, Mar-Sep 2026, remote.
- Final year of a BIS degree, in progress (not graduated).
- Location: Cairo, Egypt, working remotely.
