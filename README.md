# Hermie H. Thomas personal website

Static, fast-loading 3-page website. No build step. No external JavaScript. No external fonts.

## Pages

- `index.html` — homepage and current roles
- `work.html` — advisory lanes, proof points, previous experience, education
- `personal.html` — personal profile, books, contact

## Assets

Optimized WebP images are in `assets/img/`. Keep the filenames unchanged unless you also update the HTML references.

## Deploy on Netlify without command line

1. Sign in to Netlify.
2. Create a new site and choose manual deploy or deploy from GitHub.
3. For manual deploy, drag this whole folder into Netlify.
4. For GitHub deploy, create a GitHub repository, upload these files, then connect the repository in Netlify.
5. Publish directory: `.`
6. Build command: leave blank.

## Before public launch

- Confirm whether the phone number should remain public.
- Add a custom domain if wanted.
- Replace any logo/photo file by keeping the same filename, or update the HTML path.
- If using a custom domain, update `sitemap.xml` with full absolute URLs.
