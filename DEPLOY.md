# DEPLOY — KINGMANU CBT MASTER

## 1. Upload to GitHub (Web — no Git needed)
1. Go to github.com → New repository → name it e.g. `kingmanu-cbt-master` → Public → Create.
2. On the repo page: Add file → Upload files → drag ALL files from this zip (including `index.html`) → Commit.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` → Folder: `/ (root)` → Save.
4. Wait 1-2 min → your site is live at `https://<username>.github.io/kingmanu-cbt-master/`

## 2. Upload via Git (Terminal)
```bash
cd kingmanu-cbt-master
git init
git add .
git commit -m "feat: KINGMANU CBT MASTER v1"
git branch -M main
git remote add origin https://github.com/<username>/kingmanu-cbt-master.git
git push -u origin main
# Then enable Pages as in step 3 above.
```

## 3. Vercel

This is a static site: `index.html` and `vercel.json` are in the repository root, and there is no build step. `vercel.json` sets the output directory to the repository root.

### Import from GitHub
1. In Vercel, choose **Add New → Project** and import this repository.
2. Set **Root Directory** to the folder containing `index.html` (the repository root, `./`).
3. Set **Framework Preset** to **Other**. Leave the build and install commands empty. Keep **Output Directory** as `.` (the value in `vercel.json`).
4. Deploy. The site should open at the deployment's `.vercel.app` URL.

### Deploy with the CLI
Open a terminal in the folder containing `index.html`, then run:

```bash
npx vercel --prod
```

If the root URL still shows a Vercel 404, check the deployment's **Build Logs** and confirm the selected Root Directory contains both `index.html` and `vercel.json`. Also test the deployment's `.vercel.app` URL directly before troubleshooting a custom domain; the domain must be assigned to this Vercel project.

## 4. Netlify
- Drag-and-drop: app.netlify.com/drop → drag this folder.
- Or: New site from Git → pick repo → Publish directory: `.` → Deploy.

## 5. Custom Domain (optional)
- GitHub Pages: Settings → Pages → Custom domain → add `cbt.kingmanu.ng` → add CNAME record at your DNS provider pointing to `<username>.github.io`.
- Vercel/Netlify: Project → Domains → add domain → follow DNS instructions.

## Notes
- No build step, no secrets needed for the static build.
- For the future Node/Postgres backend, copy `.env.example` → `.env` and see `docs/API.md`.
