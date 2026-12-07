# eTICORA Ltd — Project Presentation & Funding Transparency Website

Static, responsive single-page website for **eTICORA Ltd** (Rwanda) presenting the project overview, four-month funding requirement (`RWF 15,000,000` / indicative `~€9,393` at `1 EUR = 1,596.89 RWF`), verified grant channels, and accountability commitments.

## File Structure

- `index.html` — Page structure and SEO metadata
- `styles.css` — Deep navy, white/slate, gold, cyan, and restrained red institutional fintech styling
- `config.js` — **Single file to edit** for video links, account details, EUR/RWF conversion rate, contact info, and social placeholders
- `app.js` — Renders budget allocations, video gallery, verified channels, copy buttons, and mobile navigation
- `assets/eticora-logo.png` — Official eTICORA brand logo
- `vercel.json` — Security headers and static caching rules for Vercel

---

## How to Update Content Easily

Open `config.js` in any text editor:

1. **Add Project Videos**:
   Find `videos` and paste a YouTube URL (e.g., `https://www.youtube.com/watch?v=...`), Vimeo URL, or `.mp4` path into `embedUrl` for each video slot.
2. **Update EUR / RWF Exchange Rate**:
   Update `funding.eurToRwfRate` (currently `1600`) and `funding.rateNote`. All EUR equivalents update automatically.
3. **Update Bank or Mobile Money Details**:
   Edit `channels` to modify account names, numbers, SWIFT codes, or references.
4. **Add Social Links**:
   Fill in `url` under `socialLinks` (LinkedIn, X, Instagram, YouTube).

---

## Publishing Online Using Vercel

### Method A: Fastest (GitHub + Vercel Dashboard)

1. Create a GitHub repository (e.g., `eticora-funding`) and push all files in this folder (`index.html`, `styles.css`, `app.js`, `config.js`, `vercel.json`, and `assets/`).
2. Sign in to [vercel.com](https://vercel.com) (using your GitHub account).
3. Click **Add New... → Project** and import your `eticora-funding` repository.
4. Keep **Framework Preset** as `Other` (no build command needed; output directory is `.`).
5. Click **Deploy**. Your site will be live within ~30 seconds at a `*.vercel.app` URL.

### Method B: Direct CLI Deploy (No GitHub Required)

1. Install Node.js if not already installed, then run:
   ```bash
   npm install -g vercel
   ```
2. Navigate to this project folder and deploy:
   ```bash
   cd eticora-funding
   vercel --prod
   ```
3. Follow the prompts to log in and confirm the project directory.

---

## Connecting a Custom Domain (Optional)

Custom domains are not required for static Vercel deployment. If the project owner later chooses to configure a domain, follow only the DNS instructions shown in that project's Vercel dashboard. Do not copy domain-specific IP addresses or verification values from older deployments.
