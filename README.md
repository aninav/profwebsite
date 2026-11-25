# aninav.github.io

Personal website for Anirudh Naveen. Single static page, no build step, hosted on GitHub Pages.

Live at: **https://aninav.github.io** (once deployed)

---

## Deploy in 5 steps

1. **Create the repo.** On GitHub, make a new repo named exactly `aninav.github.io`
   (it must match your username). Keep it public.

2. **Push these files** to the `main` branch:

   ```bash
   cd aninav.github.io
   git init
   git add .
   git commit -m "Initial personal site"
   git branch -M main
   git remote add origin https://github.com/aninav/aninav.github.io.git
   git push -u origin main
   ```

3. **Turn on Pages.** Repo → **Settings** → **Pages** → under "Build and deployment,"
   set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.

4. **Wait ~1 minute.** Your site goes live at `https://aninav.github.io`.

5. **Done.** Every push to `main` redeploys automatically.

---

## Editing

Everything lives in `index.html` — HTML, CSS, and a few lines of JS in one file.
To change text, open it and edit the relevant `<section>`. To add your email,
uncomment the mailto button near the bottom (search for `Add your email`).

---

## Custom domain (optional, later)

GitHub Pages only serves the free `aninav.github.io` URL out of the box. To use
your own name (e.g. `anirudhnaveen.com`):

1. Buy the domain (Cloudflare Registrar or Namecheap, ~$10–12/yr).
2. Create a file named `CNAME` in this repo containing just your domain, e.g.:

   ```
   anirudhnaveen.com
   ```

3. In your domain registrar's DNS, add these records pointing at GitHub Pages:

   - Four `A` records for the apex domain → `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` → `aninav.github.io`

4. Back in repo Settings → Pages, enter the custom domain and enable
   "Enforce HTTPS" once the cert provisions (can take up to an hour).

No code changes needed — the site is already built to work on any domain.
