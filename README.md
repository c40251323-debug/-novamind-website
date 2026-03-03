# ◈ NovaMind AI Agency

> Autonomous AI-powered content & marketing agency website.

![NovaMind](https://img.shields.io/badge/NovaMind-AI%20Agency-00ff88?style=for-the-badge&labelColor=060a12)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Hosted-GitHub%20Pages-222?style=flat-square&logo=github)

## 🚀 Live Site

**[View Live →](https://<your-username>.github.io/novamind-website/)**

> Replace `<your-username>` with your GitHub username after deploying.

## Overview

NovaMind is a fully autonomous AI-powered content agency website featuring:

- **Service catalog** — SEO Blog Posts, Social Media Packs, Email Sequences, Marketing Strategy, Website Copy, Brand Voice Guides
- **Live dashboard** — Real-time revenue, orders & leads counters with auto-generating activity feed
- **Order form** — Interactive service selector with instant order confirmation
- **Testimonials** — Social proof section with customer reviews
- **Fully responsive** — Works on mobile, tablet & desktop
- **Dark theme** — Premium dark UI with accent glow effects and animations

## Tech Stack

- Pure HTML, CSS & JavaScript (no frameworks or build tools)
- Google Fonts (Sora + JetBrains Mono)
- CSS animations & Intersection Observer API
- Single-file architecture (`index.html`)

## Quick Start

### Run Locally

Just open `index.html` in your browser — no server or build step needed.

```bash
# Or use a local server
npx serve .
```

### Deploy to GitHub Pages

1. **Create a new repository** on GitHub named `novamind-website`
2. **Push this code:**

```bash
git init
git add .
git commit -m "Initial commit — NovaMind AI Agency website"
git branch -M main
git remote add origin https://github.com/<your-username>/novamind-website.git
git push -u origin main
```

3. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under "Source", select **GitHub Actions**
   - The site will auto-deploy via the included workflow

Your site will be live at: `https://<your-username>.github.io/novamind-website/`

## Project Structure

```
novamind-website/
├── index.html              # Complete website (single file)
├── README.md               # This file
├── LICENSE                  # MIT License
├── .gitignore              # Git ignore rules
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Pages auto-deploy workflow
```

## License

MIT — free to use, modify, and distribute.
