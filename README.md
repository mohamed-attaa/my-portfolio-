# Portfolio site - Mohamed Atta

Static site, no build step. Upload the whole folder as-is.

## Deploy

- Vercel: drag the folder into a new project, or `vercel deploy --prod` from this folder. No framework preset, no build command, output directory = this folder.
- Netlify / GitHub Pages / any host: upload the folder contents to the web root.

shots/ holds review screenshots only; it is not part of the site.

Files: index.html, favicon.svg, assets/css/style.css, assets/js/main.js,
assets/img/photo.jpg, assets/img/og-image.jpg, assets/img/work/*.webp.

## Before going live

1. Social preview URLs. index.html hard-codes absolute URLs for og:image,
   og:url and twitter:image as https://my-portfolio-two-black-81.vercel.app/ .
   If the site ends up on a different domain, change those lines (search for
   "vercel.app").
2. Photo. assets/img/photo.jpg is the portrait the old site used. Replace it
   with a newer one if he has it (4:5 crop, ~760px wide).
3. Project screenshots. assets/img/work/*.webp are real screenshots taken
   27 Dec 2026, cropped to the top of each home page. Re-take if a site changes.

## Claims on the page (keep them true)

- CodiCal is the React project. COREXION, HUBWAY, CHOAMX, Numeriqan,
  Albushra and NEUMATIC are HTML/CSS/JavaScript builds; the page says so.
- Codical: React developer, Mar-Sep 2026, remote.
- Final year of a BIS degree, in progress (not graduated).
- Location: Assiut, Egypt, working remotely.

## Screenshots

shots/desktop-1440-full.png and shots/mobile-400-full.png are stitched from
viewport-height slices (headless Chrome drops images below the fold in one
long capture). The slices were taken from a temporary copy of index.html with
the sticky header set to static; that copy has been deleted.
