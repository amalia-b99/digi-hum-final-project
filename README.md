# Cliovis site

One-page site hosted with GitHub Pages.

## Structure
```
index.html                      main page (timeline, carousel, writing)
timeline/cliovis-timeline.html  your timeline (shown in an iframe)
images/                         carousel photos
```

## Edit
- Writing: search `index.html` for `WRITING SPOT` and replace the text.
- Timeline: overwrite `timeline/cliovis-timeline.html` with your HTML.
- Photos: put files in `images/`, then copy a `<figure class="slide">` block in `index.html` and change the `src`, `alt` and caption.

## Publish on GitHub Pages
1. Create a new repo on GitHub and upload these files (or `git push` them).
2. Repo **Settings > Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.
