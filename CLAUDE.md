# Dev Portfolio

Personal portfolio site for Devansh Dubey.

## Stack
Static HTML/CSS/JS — no framework, no build step. Just `index.html`.

## Preview
```bash
cd /Users/devhaikya/Documents/dev-portfolio && python3 -m http.server 8321
```

## Structure
Single page, 5 sections: Hero → Numbers → Work → Personal Builds → Footer.

- Light/dark toggle (top right), respects system preference, persists to localStorage.
- All CSS is inline in `<style>`. All JS is inline in `<script>`.
- Responsive: 3-column grid on desktop, stacks to 1 on mobile (breakpoint 600px).
- Color tokens on `:root`, redefined for `[data-theme="dark"]` and `prefers-color-scheme: dark`.

## Images
`images/` folder has screenshot placeholders. Replace `.img-slot` divs with actual `<img>` tags.

Needed screenshots:
- Mercle: 3 (dashboard, app, kiosk)
- Distracted: 2 (gameplay, landing)
- Face-scan hardware: 2 (kiosk at event, app screen)
- Personal builds: optional thumbnails for IMK, Million Land, Captain Coat

## Content source
All text content comes from `content.json` in this folder (the data dump).
Resume HTML is at `/Users/devhaikya/Documents/dd-redo/resume/resume.html`.

## Deployment
GitHub Pages on repo `radheshyamrasiya/dev-portfolio`. Domain TBD.

## Rules
- Keep it a single page. No frameworks.
- Don't put confidential company details in the source.
- Contact email: devanshdubey002@gmail.com (this is public on the resume, fine to show).
