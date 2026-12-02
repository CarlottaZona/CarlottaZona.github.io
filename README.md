# Carlotta Isabella Zona: personal website

Plain HTML and CSS, no build step.

- `index.html`: Home
- `cv.html`: CV (text) with PDF download
- `publications.html`: Publications with links
- `assets/Zona_CV.pdf`: the downloadable CV
- `assets/Zona_CV_public.tex`: LaTeX source of the public CV (no address, phone or birth date)
- `images/headshot.jpg`: homepage photo

## Publish with GitHub Pages
1. Create a repository (for a root address, name it `<username>.github.io`).
2. Upload everything in this folder to the repository root.
3. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
4. After a minute or two the site is live at `https://<username>.github.io/`.

To update the CV: recompile `Zona_CV_public.tex` on Overleaf, replace `assets/Zona_CV.pdf`, and edit `cv.html`.
