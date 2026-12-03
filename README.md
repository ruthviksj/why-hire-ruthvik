# why-should-you-hire-ruthvik

Private-in-intent application directory for GitHub Pages.

## Structure

- `/` — neutral 404 page; does not link to applications.
- `/grama-foods/` — Grama Foods application and its local assets.

## Add another company

Create a folder at the repository root, for example `company-name/`.
Put that company's `index.html` inside it. Put its images and other files
inside `company-name/assets/`. Use relative asset paths such as
`assets/logo.png` from that company's `index.html`.

The resulting URL will be:
`https://YOUR-USERNAME.github.io/why-should-you-hire-ruthvik/company-name/`

## Publish

In GitHub: Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

## Important privacy note

A public GitHub repository and its GitHub Pages site are publicly accessible.
The neutral root page only removes the directory landing page; it does not
make the repository or company subpages private or secret. Anyone with a URL
can visit a subpage, and the repository files can be inspected.
