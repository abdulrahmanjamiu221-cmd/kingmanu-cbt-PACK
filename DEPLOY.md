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
```bash
npm i -g vercel
vercel
```
Or: vercel.com → New Project → Import Git Repository → Deploy.

## 4. Netlify
- Drag-and-drop: app.netlify.com/drop → drag this folder.
- Or: New site from Git → pick repo → Publish directory: `.` → Deploy.

## 5. Custom Domain (optional)
- GitHub Pages: Settings → Pages → Custom domain → add `cbt.kingmanu.ng` → add CNAME record at your DNS provider pointing to `<username>.github.io`.
- Vercel/Netlify: Project → Domains → add domain → follow DNS instructions.

## Notes
- No build step, no secrets needed for the static build.
- For the future Node/Postgres backend, copy `.env.example` → `.env` and see `docs/API.md`.
