# Minimal GitHub Pages site

This repository holds a tiny static site ready for GitHub Pages.

Quick start

1. Create a new GitHub repository (or use an existing one).
2. Push these files to the repository's `main` branch:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:USERNAME/REPO.git
git push -u origin main
```

3. Enable GitHub Pages in the repository Settings → Pages and choose `main` branch and `/ (root)`.

Preview locally:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Customize `index.html` and `styles.css` as desired.
