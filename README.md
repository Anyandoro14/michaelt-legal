# Hosting the Legal Pages (for Intuit Production Credentials)

Intuit requires public, HTTPS-accessible URLs for the EULA and Privacy Policy before flipping an app to Production. You have two fast, free options.

---

## Option A — GitHub Pages (recommended, 3 minutes)

1. Create a new **public** GitHub repo named `michaelt-legal`.
2. From this `legal/` directory:
   ```bash
   cd legal
   git init
   git add .
   git commit -m "Legal pages for Intuit production credentials"
   git branch -M main
   git remote add origin git@github.com:<your-username>/michaelt-legal.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages → Build and deployment**.
   - Source: **Deploy from a branch**
   - Branch: `main` / folder: `/ (root)` → **Save**.
4. Wait ~60 seconds. Your pages will be live at:
   - `https://<your-username>.github.io/michaelt-legal/`
   - `https://<your-username>.github.io/michaelt-legal/eula.html`
   - `https://<your-username>.github.io/michaelt-legal/privacy-policy.html`

Paste the **EULA** and **Privacy Policy** URLs into the Intuit Developer form.

## Option B — Cloudflare Pages (if you want a custom domain)

1. Point a domain (e.g., `michaelt.ca`) at Cloudflare.
2. Create a Cloudflare Pages project, upload this `legal/` folder (or connect the repo from Option A).
3. Add a custom domain like `legal.michaelt.ca`.
4. Final URLs:
   - `https://legal.michaelt.ca/eula.html`
   - `https://legal.michaelt.ca/privacy-policy.html`

---

## Before you publish

Open both `eula.html` and `privacy-policy.html` and update these if needed:

- Effective / last-updated dates (currently **April 16, 2026**).
- Contact email (`legal@michaelt.ca`, `privacy@michaelt.ca`) — replace with a real mailbox you monitor. Intuit sometimes emails the contact address during review.
- Province of incorporation — currently **British Columbia**. If Michaelt Enablement Consulting Inc. is federally incorporated or incorporated elsewhere, update the governing-law clause in `eula.html` Section 13 and the office reference in `privacy-policy.html` Section 14.

## Nice-to-have

A `robots.txt` so the pages don't get indexed if you prefer low visibility:
```
User-agent: *
Disallow: /
```
(Intuit does not require the pages to be indexed — only publicly reachable.)
