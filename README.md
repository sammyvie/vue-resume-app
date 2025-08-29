
# Vue Resume Starter (for your class activity)

A minimal Vue 3 + Vite starter focused on building a Resume/CV page.

## Prerequisites
- **Node.js** (recommended: Node 20.19+ or 22.12+). Check with: `node -v`
- **Git** installed and a GitHub account. Check with: `git --version`
- **VS Code** with the **Vue - Official** extension (for `.vue` syntax support).

## Create your Vue app (official way)
```bash
npm create vue@latest
# (answer the prompts — you can keep defaults)
cd <your-project-name>
npm install
npm run dev
```
Open the shown **Local** URL (usually `http://localhost:5173/`).

## Using the included starter instead
If you just want to run this starter:
```bash
npm install
npm run dev
```

## Add your info
Edit `src/data/resume.js` and customize `src/pages/Resume.vue` styles.

## Push to GitHub (public)
```bash
git init
git add .
git commit -m "Initial commit: Vue resume app"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Make sure the repository visibility is **Public** on GitHub.

## Build for production (optional)
```bash
npm run build
npm run preview
```
