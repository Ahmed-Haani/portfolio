# Ahmed Hani — Portfolio 2026

Static portfolio, built with HTML, CSS and vanilla JavaScript. No dependencies, API keys, or build process.

## Run
Open `index.html` in a browser, or serve the directory with `python -m http.server 8000` and visit `http://localhost:8000`.

## Customize
- `projects.js`: project descriptions, public GitHub links, website links, download links and featured entries.
- `index.html`: biography, contact information and Android section.
- `style.css`: colors, spacing, responsive layout and concept graphics.
- `app.js`: filtering, searching, sorting, details, theme and navigation.

## Before publishing
Confirm the Android file is Rallyform X and that it is intended for public sharing; verify Google Drive visitor permissions. Website links were supplied previously and were not live-tested. Verify the public contact email from the prior portfolio. Project artwork is illustrative, not actual screenshots. Security-related legacy entries are descriptive only. The profile README, private repository and location-finder source are not linked in project cards. The old private/hidden pages are intentionally excluded. Add missing links only when their destinations are known and suitable for public sharing.

Deploy the entire folder to a static host such as GitHub Pages. No backend or tracking scripts are included.

## Screenshots and LinkedIn
LinkedIn profile links appear in the hero, contact section and footer. Actual screenshots were not accessible through public LinkedIn lookup. Place your own images in `assets/screenshots/` and add a `screenshots` array to the corresponding project in `projects.js` (see the folder README). The first screenshot becomes the featured cover; all screenshots appear in project details. Projects without screenshots retain labeled concept artwork.

## Motion edition
- The hero includes a locally rendered constellation, pointer-reactive orbit, animated typography and floating design tags.
- The project spotlight is manually controlled. Press `/` to focus project search. The pause button in the navigation stops decorative motion and remembers the preference. Reduced-motion preferences are respected.
- Instagram, LinkedIn and GitHub links appear in the main contact area. No social embeds or tracking are loaded.
- `index.html`, `style.css`, `projects.js` and `app.js` remain independently editable. Screenshot folders are included; all placeholder artwork is clearly marked as a concept graphic.

## Experience Edition and project management
Open manage.html locally (prefer a local HTTP server) to add or edit projects, including screenshots, case-study text, featured status, website, GitHub and download URLs. Click Save draft before exporting. Download projects.js, replace the existing file, and redeploy. Back up JSON to move drafts between browsers. JSON import replaces the entire draft collection after confirmation. Drafts do not update the public site automatically. The manager is not a secure admin panel; do not publish manage.html, manage.js or manage.css. Keep those files locally. New entries can appear in the project archive and featured list; the fixed Rallyform X banner is independently edited in index.html. The site adds a live gradient demo, case-story details, a value section, Ctrl/Cmd+K project search and a professional view toggle. Motion can be disabled.

### Featured project autoplay
The spotlight advances every 5 seconds while visible. Previous/next, dots and a pause/play button remain available. Hover, keyboard focus, open dialogs, hidden tabs, reduced-motion preference and Professional mode suspend autoplay. The full featured grid remains static for browsing.
