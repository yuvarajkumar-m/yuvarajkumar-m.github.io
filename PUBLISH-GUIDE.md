# Portfolio – GitHub Pages publish guide

## Files that go on GitHub (upload ONLY these)
| File | Why |
|---|---|
| `index.html` | The portfolio page |
| `Yuvarajkumar_M_BIM_Modeler_CV.pdf` | "Download CV" button links here |
| `assets/profile.webp` | Your photo (was embedded inside the HTML before) |
| `robots.txt`, `sitemap.xml` | Help Google find and index the site |

Do NOT upload: `.docx`, `Yuvarajkumar_M_BIM_Modeler_CV (1).pdf`, `index.backup.html` (`.gitignore` already blocks them).

## Step 1 – Create the repo (best name for HR)
1. Sign in at https://github.com
2. New repository → name it exactly **`yuvarajkumar-m.github.io`** → Public → Create.
   (This gives the short link `https://yuvarajkumar-m.github.io/` – easiest for HR to remember.)

## Step 2 – Username already filled in (yuvarajkumar-m)

## Step 3 – Upload
On the repo page → **Add file → Upload files** → drag `index.html`, the CV PDF, `robots.txt`, `sitemap.xml` and the whole `assets` folder → **Commit changes**.

## Step 4 – Turn on Pages
Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
Wait 1–2 minutes. Your site: `https://yuvarajkumar-m.github.io/`

## Step 5 – Make HR and recruiters see it
1. **LinkedIn**: Profile → Edit intro → *Website* → add the link. Also add it in *Featured* section.
   Then test the preview card at https://www.linkedin.com/post-inspector/
2. **CV**: add the link in the CV header (next to LinkedIn) in the .docx, export PDF again, replace the PDF on GitHub.
3. **Naukri / Indeed / Foundit / Bayt / GulfTalent**: add it in the "Online profile / Portfolio" field.
4. **Email signature + WhatsApp about**: paste the link.
5. **Google**: https://search.google.com/search-console → Add property (URL prefix) → verify with the HTML-tag method (paste the meta tag into `index.html` `<head>`) → Sitemaps → submit `sitemap.xml`. Google search for your name will show the site in a few days/weeks.

## Updating later (new job, new project, new CV)
1. Edit `index.html` / replace the PDF here (keep the same file name).
2. GitHub repo → open the file → pencil icon (or Upload files again with the same name) → Commit.
3. Site updates automatically in 1–2 minutes. Hard refresh (Ctrl+F5) to see it.
4. On LinkedIn, post "Updated my portfolio: <link>" so recruiters see the change.
