# Rakan's Cinema 🎞️

A movie recommendation site tailored to Rakan's taste — 339 American (and a few essential foreign) films, filterable by **vibe**, **era**, and **length**, each with Letterboxd / IMDb / Metacritic ratings. Built from a personal Letterboxd ratings export; only shows unwatched films.

This is a **static site** — everything (all film data, ratings, filters) is baked into `public/index.html`. There is no build step and no server.

---

## Deploy to Vercel

### Option A — Drag & drop (easiest, no tools)

1. Go to **https://vercel.com** and sign in (free account).
2. Click **Add New… → Project**.
3. When it asks to import a Git repo, look for the **deploy a template / upload** flow, or use the CLI option below.
   - *(Vercel's dashboard prefers Git. If you don't want Git, use Option B — it's the fastest path without a repo.)*

### Option B — Vercel CLI (fastest, no Git needed)

1. Install Node.js if you don't have it: https://nodejs.org
2. In a terminal, install the CLI:
   ```
   npm i -g vercel
   ```
3. From inside this folder, run:
   ```
   vercel
   ```
4. Follow the prompts (accept the defaults). When it finishes, it prints your live URL.
5. To push it live to production:
   ```
   vercel --prod
   ```

### Option C — GitHub + Vercel (best for keeping it updated)

1. Create a new GitHub repository and upload this whole folder.
2. In Vercel: **Add New… → Project → Import** your repo.
3. Framework preset: **Other**. Build command: leave empty. Output directory: **public**.
4. Click **Deploy**.

---

## Project structure

```
rakans-cinema/
├── public/
│   └── index.html      ← the entire site (self-contained)
├── vercel.json         ← static hosting config (clean URLs)
├── package.json        ← project metadata
└── README.md           ← this file
```

## Run it locally

Just open `public/index.html` in any browser. Or serve it:

```
npx serve public
```

## Note

The page loads React, Babel, and Google Fonts from public CDNs, so an internet connection is needed when the page first loads. The film data itself is local to the file.
