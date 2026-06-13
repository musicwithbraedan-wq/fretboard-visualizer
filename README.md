# Fretboard Visualizer

A standalone, single-file fretboard visualizer tool (HTML + CSS + JS, no backend).

## How updates work

This repo is the single source of truth. No more emailing HTML files back and forth.

1. Make changes to `index.html` (work on a branch).
2. Push to GitHub.
3. Vercel auto-generates a **preview link** for the branch — share it for review.
4. Once approved, merge to `main` and Vercel deploys it to the live site.
5. To roll back, revert to an earlier commit — Vercel redeploys the old version.

## Live site

Hosted on Vercel. Production = `main` branch.

## Files

- `index.html` — the entire tool, self-contained.
