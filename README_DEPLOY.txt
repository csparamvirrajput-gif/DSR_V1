DSR Website – Vercel Deploy Notes (no code changes made)

1) Option A – Dashboard (no CLI)
   - Unzip this file locally.
   - Go to https://vercel.com/new and drag the **unzipped folder** into the window.
   - When asked:
       • Framework Preset: “Other”
       • Build Command: (leave empty)
       • Output Directory: .  (root)
   - Click Deploy.

2) Option B – CLI
   - Install:  npm i -g vercel
   - Unzip, cd into the folder, then run:  vercel
   - Accept defaults (Framework: Other, no build command).

Files included:
   - index.html, styles.css, app.js
   - /assets/* (icons, logo, promoter image)
   - vercel.json (static caching for assets)
