# The 20% War — challenge poster site

A single self-contained `index.html`. No build step, no dependencies.

## Add your photos (2 minutes)

Drop two square-ish images into `assets/`:

```
challenge-site/
  index.html
  assets/
    yash.jpg     ← your photo
    jeevan.jpg   ← Jeevan's photo
```

Until the files exist, the site shows Y / J initials in the portrait circles —
nothing breaks.

## Update the stats

Open `index.html`, find the `UPDATE ZONE` comment near the bottom, and edit the
`DATA` object (solved counts, rating, badges, `statsAsOf` date). Everything on
the page — bars, gap number, table, footer — re-derives from it.

## Deploy

**GitHub Pages:** push this folder to a repo → Settings → Pages → deploy from
branch → root. Done.

**Vercel:** `npx vercel` inside this folder, or import the repo at vercel.com.
No framework preset needed — it's static.
