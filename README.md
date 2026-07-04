# GRE Math Trainer — AI Edition

Part of the **Theorem** product line (shared π-mark brand with GRE Math Trainer — Full Edition,
in the sibling `Lemma-app-full` repo, org `Lemma-app`). Single-file PWA, no build step.

- **Live file:** `gre_ai_v2.html` (also served via `index.html` redirect for GitHub Pages)
- **Dev codename convention:** mathematicians, alphabetical. This build: **Abel**.
- **Persisted localStorage key (never rename):** `gre_ai_v3`
- **PWA assets:** `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`

## Deploy checklist
- [ ] Bump `CACHE_VERSION` in `sw.js` in the **same commit** as any other change.
- [ ] Never rename `gre_ai_v3` in localStorage — it holds all student progress, weak-spot
      stats, sessions, and the fun-fact rotation timestamp.
- [ ] Test the four session loops (Train, Weak-spot drill) still stop exactly at the chosen
      count (5–50) and show the summary screen before shipping.

## Coach tab
Runs entirely locally — no network call, no API key. Coaching text is generated from
conditionals over the student's own `qStats`/`history` in `gre_ai_v3`.
