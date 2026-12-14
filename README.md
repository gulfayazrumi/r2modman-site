# R2ModMan website prototype

A fast static website for GitHub Pages. It has no build step and does not store application binaries.

## Pages

- `index.html` — overview
- `download.html` — Windows and Linux release files
- `troubleshooting.html` — support guide
- `contact.html` — static email handoff form
- `privacy.html` — privacy policy
- `disclaimer.html` — disclaimer
- `404.html` — not-found page

## Deploy

1. Create a public GitHub repository.
2. Push this folder to the repository's `main` branch.
3. In repository settings, open **Pages**.
4. Set **Source** to **GitHub Actions**.
5. The included workflow deploys the site automatically.

For a project Pages URL, the site will be available at `https://USERNAME.github.io/REPOSITORY/`. For the custom domain `r2modman.com`, configure DNS and the custom domain in repository Pages settings.

## Update a release

The current release is `3.2.21`. Update the release links and version text in `download.html` when a new release is published. Keep the official GitHub release asset names and URLs exact.

The contact form is intentionally static for the prototype. It opens the visitor's email application and does not store form data. Connect it to a secure form service before production use if a serverless form is required.
