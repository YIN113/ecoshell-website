# ecosheLL Official B2B Website

Trilingual (`繁體中文` / `English` / `日本語`) single-page static B2B website for **ecosheLL 益酷環保科技**, designed for Hong Kong & Japanese catering inquiries, sample trial applications, bulk pre-order estimation, and Muse AI customer support integration.

## Folder Structure

```text
ecoshell-website/
├── index.html                  # Self-contained trilingual website (zero external CDN deps)
├── assets/
│   ├── video_1.mp4             # Promo video (1280×720 HD, ~3.4 MB)
│   ├── poster.jpg              # Clean 16:9 video poster image
│   ├── logo-ecoshell.png       # Optimized transparent-bg logo
│   └── safety-badge.png        # Optimized transparent-bg standards badge
├── .nojekyll                   # Disable Jekyll on GitHub Pages
├── .gitignore
├── robots.txt
├── README.md
└── ANTIGRAVITY_PROMPT.md       # Ready-to-paste instructions for Google Antigravity
```

## Quick Configuration

Update `window.ECOSHELL_CONFIG` near the top of `index.html` before public launch:

```js
window.ECOSHELL_CONFIG = {
  contactEmail: "hello@ecoshell.hk",
  museUrl: "",      // Optional: external Muse AI page URL
  webhookUrl: "",   // Optional: Make.com / Muse AI webhook endpoint for forms & live chat
  brandName: "ecosheLL"
};
```

You can also test settings, preview replacement media, and export browser-stored trial/order records as CSV (UTF-8 with BOM) via the footer button **「後台 / Muse 設定」**.

## Deploy via GitHub

### Option A: GitHub Pages
1. Push this folder to a GitHub repository (e.g., `ecoshell-website`).
2. Go to **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**.

### Option B: Cloudflare Pages / Netlify
Connect the GitHub repository (Build command: leave blank; Output directory: `/` or `.`).

## Pre-Launch Audit Checklist
- [ ] Confirm `hello@ecoshell.hk` mailbox is active and receiving mail (or update `contactEmail`).
- [ ] Before public promotional launch, ensure third-party lab reports substantiate every standard claim appearing inside `assets/video_1.mp4` and `assets/safety-badge.png`.
- [ ] Set `webhookUrl` if you want form submissions and Muse AI chats routed externally (static sites only store submissions in visitor `localStorage` otherwise).
- [ ] Verify no confidential formulation ratios, supplier info, or private data exist in the repository before setting it to Public.
