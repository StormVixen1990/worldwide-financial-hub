# Worldwide Financial Hub - Ready Project Files

This package contains the minimal Next.js project files and public data you can copy into your local clone folder and push to GitHub, then deploy to Vercel.

## Quick steps (easy)

1. **Download** this ZIP and unzip into a folder on your computer.
2. **Open Terminal** and `cd` into your cloned repo folder, e.g.:
   ```bash
   cd ~/projects/worldwide-financial-hub
   ```
3. **Copy** the files from the unzipped folder into your cloned repo folder (see example commands below).
   - On macOS / Linux:
     ```bash
     cp -r /path/to/unzipped/* /path/to/your/cloned/repo/
     ```
   - On Windows (PowerShell):
     ```powershell
     Copy-Item -Path C:\path\to\unzipped\* -Destination C:\path\to\cloned\repo -Recurse
     ```
4. **Commit & push** to GitHub:
   ```bash
   git add .
   git commit -m "Add project files and dataset"
   git push origin main
   ```
5. **Deploy to Vercel**:
   - Go to https://vercel.com → New Project → Import the GitHub repo `StormVixen1990/worldwide-financial-hub`.
   - Deploy (Next.js is auto-detected).

6. **Point domain** (if needed): Add `worldwidefinancialhub.com` in Vercel → Domains. Follow DNS instructions if registrar not Vercel.

---

## Files included
- `pages/` — Next.js pages and api routes
- `public/data/countries.rich.json` — full dataset (auto-generated)
- `public/data/affiliates.json` — placeholder affiliate links
- `public/sitemap.xml` & `public/robots.txt`
- `scripts/generate-sitemap.js` — regenerate sitemap after changes
- `README.md`, `package.json`

If you want, I can also commit these files directly to your GitHub repo if you give me access to push (or you can copy them and push).

If anything is unclear, tell me whether you want **command-line** steps or **GitHub Desktop** steps, and I'll tailor the instructions.