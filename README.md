# firman-witoelar.github.io

Personal academic site for Firman Witoelar, migrated from Google Sites
(https://sites.google.com/view/firman-witoelar) to a static site suitable
for GitHub Pages.

## Structure

```
index.html        # the whole site (single page)
assets/style.css   # styling
```

## Publish it on GitHub Pages

1. Create a new repository on GitHub (e.g. `firman-witoelar.github.io` for a
   user-root site, or any name like `firman-site` for a project site).
2. From this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Migrate site from Google Sites"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   choose branch `main`, folder `/ (root)`, then Save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`
   (or `https://<your-username>.github.io/` if you used the special
   `<username>.github.io` repo name).

## Editing content later

All content lives directly in `index.html`, grouped into sections
(Working papers, Published papers, Books, Chapters, Current research,
Completed projects). Add a new `<li class="pub-title">…</li>` to add a
publication, or a new `.project` block for a research project.
