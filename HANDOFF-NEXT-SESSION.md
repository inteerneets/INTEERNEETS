# INTEERNEETS – Handoff for Next Session (Restored to `ef584c7` Nov 18 Baseline)

The live site code is now restored to **`ef584c7`** (2026-11-18 — the last clean version before the Nov 24–25 changes), while keeping all your `content/*.json` saves untouched.

---

## 1. Where Everything Lives

- **Live site:** https://inteerneets.inteerneets.workers.dev
- **Editor:** https://inteerneets.inteerneets.workers.dev/admin/
- **Preview URL (for testing without touching live):** https://preview-inteerneets.inteerneets.workers.dev (`npx wrangler versions upload --preview-alias preview`)
- **Git clone (author, test, commit, push here):** `C:\Users\xxx\Documents\GitHub\INTEERNEETS` (branch `main`)
- **Desktop deploy mirror (what `wrangler deploy` uploads):** `C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB`
- **Git binary:** `$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`
- **Backup tags on GitHub (never deleted):**
  - `backup-before-revert-to-4b464fc` — full Nov 25 / Dec 1 state (`d835ed6`) containing all Phase 3 features (`#cart-fast`, red/black fade, `marquee.js`, zoomed drag/snap/push, unlimited page growth, 8-handle widget resize, etc.).
  - `backup-before-revert` — earlier Nov 24 backup before the first revert.

---

## 2. What Is Live Right Now (`ef584c7` Code + Latest `content/*.json`)

- **Clean Nov 18 site & editor:** No `</> Widget` button, no picture `Link URL` / shadow-glow, no `marquee.js` scrolling text, no `#cart-fast` top-right overlay, no Nov 24–25 drag/canvas rewrites.
- **Original features intact:** Scaled stage desktop layout, stacked mobile layout, Printful-style Shop with categories/subcategories/search/sort/color swatches, custom black/red product page, glass scrollbar (`glass-scroll.js`), Spotify player (`spotify-player.js`), and security hardening (`d25943e`).
- **User's saved pages (`content/*.json`):** Untouched (`page-home.json`, `page-shop.json`, `page-product-*.json`, `settings.json`, etc.).

---

## 3. Features to Build Cleanly Next Session (On Top of `ef584c7`)

Add **one feature at a time**, verify in headless Chromium (`node server.js` on port `8000`), upload to **Preview** (`https://preview-inteerneets.inteerneets.workers.dev`), and only deploy to live after you approve:

1. **Dynamic variant price sync (`shopify-shop.js`):**
   - Query `price { amount currencyCode }` on `variants(first:100){nodes{...}}` and update `.pg-price` when size/options change (`variantPriceUpdate`, matching `selectedOptions`).
   - Reference commit: `4b464fc` (Shopify query & matcher only, without widgets/other changes).
2. **SoundCloud playlist player (`soundcloud-player.js`, optional if replacing Spotify):**
   - Reference commit: `6a20726`.
3. **Always-visible transparent Cart button (`#cart-fast`) with smooth red ↔ black fade:**
   - Top-right icon + count from `localStorage.ish_cart`, no box/outline/shadow, smooth `color` fade to black over red backgrounds (`#ff0000` / `#f80000`) and back to red on all other pages.
   - Reference commits in `backup-before-revert-to-4b464fc`: `71f3fce`..`61df696`.
4. **Scrolling text (`marquee.js`), `Scroll/Align` panel & independent text width resize:**
   - Reference commits in `backup-before-revert-to-4b464fc`: `1afa6c2`, `620b83b`, `bfb977e`, `3df4cd2`.
5. **Editor drag/snap/push & unlimited downward page height:**
   - Reference commits in `backup-before-revert-to-4b464fc`: `33d5359`, `004dfdd`, `3df4cd2`, `71f3fce`, `9e7bd3d`.
6. **Embed / Widget block & picture links (only if wanted):**
   - Reference commits in `backup-before-revert-to-4b464fc`: `33d5359`, `004dfdd`, `bfb977e`, `71f3fce`.

---

## 4. Deploy & Preview Routine (Always Follow This Order)

```powershell
$git = "$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe"
cd "C:\Users\xxx\Documents\GitHub\INTEERNEETS"
& $git checkout -- content                      # drop any local test saves to content/
& $git add -A . ; & $git reset -q HANDOFF-DETAILED.md
& $git commit -m "message"
$token = [Environment]::GetEnvironmentVariable('GH_PUSH_TOKEN','User')
$auth  = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("x-access-token:$token"))
$gh = @('-c','credential.helper=','-c',"http.https://github.com/.extraheader=AUTHORIZATION: basic $auth")
& $git @gh pull --rebase origin main            # REQUIRED: preserve live editor saves
& $git @gh push origin main
robocopy "C:\Users\xxx\Documents\GitHub\INTEERNEETS" "C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB" /MIR /XD .git .wrangler node_modules /XF HANDOFF-DETAILED.md
cd "C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB"
npx wrangler versions upload --preview-alias preview   # test on preview URL first
npx wrangler deploy                                    # promote to live when ready
```
