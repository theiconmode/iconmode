# ICON MODE — Final media hub

Sports × Music × Style × Culture. This is a static site designed for GitHub Pages.

## Preview locally

Open `index.html` in a browser. All internal navigation and local images use relative links.

For a server preview (optional): open Terminal in this folder, run `python3 -m http.server 8000`, then visit `http://localhost:8000`.

## Publish at theiconmode.github.io

1. Create the GitHub organization `theiconmode` (if available).
2. Under that organization, create a **public** repo named `theiconmode.github.io`.
3. Upload **all files in this folder**, not the ZIP and not a parent folder. Keep `index.html` at repository root.
4. Commit the files to `main`.
5. Repo Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
6. Once deployment succeeds, open `https://theiconmode.github.io/`.
7. Verify logo, all 4 images, all 4 complete story pages, Videos, Podcast, About, and mobile menu.

## Current media destinations

- YouTube: https://www.youtube.com/@TheIconMode
- Spotify: https://open.spotify.com/user/31sq3x4ndm3m7xb2bh2nuevnr5ea

The Spotify link is a **user profile**, not an individual podcast show. The Podcast page links directly to the profile provided. Replace that link with a dedicated podcast/show URL if you publish one later.

## Editing

- Homepage: `index.html`
- Articles index: `articles.html`
- Full stories: four `story-*.html` files
- YouTube and Spotify pages: `videos.html` and `podcast.html`
- Layout and colors: `style.css`
- Mobile menu and category filters: `site.js`

Keep all files at the repository root when uploading through GitHub's web interface. Never upload the ZIP as the website.
