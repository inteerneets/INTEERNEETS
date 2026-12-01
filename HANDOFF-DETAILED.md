# INTEERNEETS: Detailed Handoff (everything done in the Claude session of 2026-11-24)

Companion files in the project folder: `CLAUDE.md` (architecture and rules), `HANDOFF.md` (credentials, original to-do), `UPDATED_HANDOFF.md`, `HANDOFF-SESSION-2.md`, `HANDOFF-FULL.md`.
Credentials are not repeated here; they are in `HANDOFF.md`.

This file has two parts: **A** is work done in this conversation; **B** is work that is in the repo now but was NOT done in this conversation (so it is described from git history and the files only). Section 3 is the state that was verified at the time of writing.

---

## 1. Environment and how the work was done

- Two folders hold the same project. **Desktop** `C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB` is the working copy and the folder `npx wrangler deploy` uploads. **Git clone** `C:\Users\xxx\Documents\GitHub\INTEERNEETS` is what gets committed. Edits were made in Desktop first, then copied to the clone.
- Claude's Linux sandbox could edit both folders, run `node --check`, and run `git add` / `git commit`. It could **not** push to GitHub (HTTP 403 from the egress proxy), could not open the live site, and could not install a headless browser (`pip install playwright` found no distribution). Push and deploy were always run by the user in PowerShell.
- Stale `.git/HEAD.lock` and `.git/index.lock` repeatedly blocked commits until delete permission was granted for the clone folder; they were cleared and commits then worked.
- Nothing in part A was ever run in a browser. Verification was syntax checks (`node --check` on `editor.js`, `shopify-shop.js`, and both inline scripts of `index.html`), `grep` checks, `diff` between the two folders, and one code review by a sub-agent that found one bug (below).

---

## 2. Part A: what was done in this conversation, in order

### 2.1 Original three features (from HANDOFF.md)

1. **Dynamic price on variant change** (`shopify-shop.js`)
   - `varPick(sel, d)` no longer returns early for non-color options. Color changes still call `galReg[key](value)`; every change now also calls new `variantPriceUpdate(d, wr, key)`.
   - `variantPriceUpdate` reads each `<select name=...>` value in the Shopify iframe, loads product data from the existing `window.__ishCache.p` promise, picks the variant whose `selectedOptions` agree with the chosen values (best match: most agreeing options, no conflicting option), and sets `.pg-price` text with `money(price.amount, price.currencyCode)`.
   - The GraphQL fragment already requested `price { amount currencyCode }`; nothing was added there.
2. **Embed / Widget block** (`admin/index.html`, `admin/editor.js`)
   - Toolbar button `#btn-add-widget` (`</> Widget`) placed after the Playlist button. Handler prompts for HTML/iframe code and appends a `.custom-widget-block` (absolute, 380px wide, min-height 160px) with resize handles on all sides.
   - Later change: if a widget block is already selected, the button prompts with its current code and replaces it via `sel.components(newCode)` instead of creating a new block.
   - Added a Studio sidebar block "Embed / Widget" (`bm.add('custom-widget', ...)`) after "Shopify Products". It is a dashed placeholder box whose text tells the user to click it and use the Widget button.
   - Someone other than Claude added `injectWidgetEditorCss()` (children of `.custom-widget-block` get `pointer-events:none`, block gets `cursor:move`) and `makeWidgetResizable()`; committed as `f71ac54`.
   - Last Claude edit (commit `82b0383`): `makeWidgetResizable()` also does `c.set({ draggable: true, dmode: 'absolute' })` so widgets should drag freely without the global Free Drag toggle. **Untested.**
3. **Image link + shadow/glow** (`admin/index.html`, `admin/editor.js`, `index.html`)
   - Picture panel (`#image-panel`) got `#bi-link` (Link URL) and `#bi-shadow-section` / `#bi-shadow-box` (shadow editor from the existing `makeShadowEditor`, applied as `filter: drop-shadow(...)`, shown only when a link is set).
   - `setImageLink()` stores `data-link` and `cursor:pointer`; clearing uses `removeAttributes(['data-link'])` (the sub-agent review caught that a plain string argument was a bug). Later change: if the picture is wrapped in an `<a>`, that `<a>`'s `href` is kept in sync too.
   - `syncImagePanel` is wrapped to fill the link field and the shadow editor.
   - `index.html` has a global click handler: `[data-link]` opens `http(s)` URLs in a new tab (`noopener`), anything else navigates in the same tab.

### 2.2 Extra requests from the user

4. **Less lag** (`index.html`): added `cacheSectionOffsets()` (called once, then from `fitAll()`), and `blend()` / `update()` read cached offsets instead of calling `getBoundingClientRect()` for every section on every scroll frame. `.bg-layer` got `will-change: transform, opacity; contain: layout style`.
5. **Cart button top-right, always visible**: CSS block in `index.html` and a rewritten `cartSideCss()` in `shopify-shop.js`: toggle `position:fixed; top:12px; right:16px; z-index:110`; cart drawer anchored right and slides in with `translateX`. The old `cart_side` branch was removed.
6. **Product page no zoom when opening the size dropdown** (`index.html`): `productFit()` now scales by viewport width only (`vw / g.rw`) and sets the section height so the overlay scrolls with the glass scrollbar. The product `ResizeObserver` only calls the full re-layout when viewport width changed; on height-only changes it just updates the wrapper height and redraws the glass scrollbar. This replaced the "scale down until it fits the window" logic.

### 2.3 Documentation and bookkeeping

- Wrote `HANDOFF-SESSION-2.md`, then `HANDOFF-FULL.md`, now this file. Updated `CLAUDE.md` (cart no longer flush-left; rules 6-9: product page scrolls, scroll performance, widget block, image links).
- Saved project notes and the user's workflow rules to Claude's memory.
- Commits made from the sandbox: `963e7e5` (Studio widget block), `4b464fc` (perf, cart, product scroll, widget fill-selected, image link sync, price matcher, CLAUDE.md), `82b0383` (widget `dmode`). Earlier commit `e422dd2` was the first three features. The user ran every push and every `wrangler deploy`.

### 2.4 Things Claude got wrong or did badly (so the next person does not repeat them)

- Started without reading the full handoff; the user had to insist twice. Read it in full later; it contains nothing about sidebar or search sizes.
- Told the user "no setup change needed" when the network allowlist was the real blocker for pushing and for checking the live site.
- Reported features as done before any browser test.
- Gave a wrong first explanation of why a commit "did nothing": the commit and push had in fact succeeded earlier.
- First deploy attempt looked like "nothing changed" because the user had not yet pushed/deployed; Claude could not verify the live site from the sandbox.

---

## 3. State verified at time of writing (read from the files and git, not from the live site)

- Git clone `main` equals `origin/main` at `cc4c6f3`. Recent history: `cc4c6f3`, `2f3ce26`, `cc32d50` = "Editor: update settings / page list / home page [skip ci]" at 23:20 (saved from the live editor, so the live editor and `/api/save-page` work); `80bb6a4` "fix: cart flush-right; glass scrollbar on widgets (inner mode)"; `95fb5e1` "Create HANDOFF-FULL.md"; `82b0383` widget `dmode`; `4b464fc`; `f71ac54`.
- The clone shows `content/page-home.json`, `content/pages.json`, `content/settings.json` as modified. Earlier in the session such "modifications" were pure line-ending differences. **Run `git diff --ignore-space-at-eol` and `git pull` before touching these; do not `git add -A` blindly and do not overwrite them.**
- Desktop and clone copies of `index.html`, `shopify-shop.js`, `glass-scroll.js`, `soundcloud-player.js`, `admin/index.html`, `admin/editor.js`, `admin/editor.css`, `CLAUDE.md`, `HANDOFF-FULL.md` are byte-identical.
- Cache-bust strings now in both HTML files: `glass-scroll.js`, `shopify-shop.js`, `soundcloud-player.js` = `?v=20261124g`; `editor.js` = `?v=20261124e`.
- The `dmode: 'absolute'` widget fix is present in `admin/editor.js`.
- **Deploy status is unknown.** The last deploy seen in this conversation was version `ad7d1506-a6db-4fe1-ae59-9d76cfbd1281`, which matched commit `4b464fc`. Nobody confirmed a deploy of `82b0383` or `80bb6a4`. The version before that was `49cc9048-9de3-4ab2-8e3e-450f7cc2874e`.

To deploy whatever is in the Desktop folder (PowerShell):
```powershell
cd "C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB"
npx wrangler deploy
```
To push: use the `GH_PUSH_TOKEN` command from `HANDOFF.md` (git binary at `$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`; pass `--no-pager` to `git log` or it fails looking for `less`).

---

## 4. Part B: changes found in the repo that were NOT made in this conversation

Evidence: commit `80bb6a4`, edits to `CLAUDE.md` (new rules 10 and 11 and a rewritten glass-scrollbar section), and a note in Claude's memory file from a separate session. Claude in this conversation did not write, review, or test any of this.

- **Cart edge:** `injectFrameFonts()` in `shopify-shop.js` forces `.shopify-buy__cart-toggle` to `border-radius: <r> 0 0 <r>` so the pinned cart's straight edge sits flush against the right screen edge (rule 10 in CLAUDE.md). The `cart_side` branch was removed there.
- **Glass scrollbar on widgets:** `glass-scroll.js` gained an inner mode, `glassScroll({el, inner:true})`, and `glassScrollAll(root)`, which auto-attaches to every `[data-glass-scroll]` element and watches for new nodes. The SoundCloud playlist list (`.scx-list`) is wired in `soundcloud-player.js`. `glass-scroll.js` loads on the live site (`index.html`, `404.html`) only, not in the editor (rule 11).
- The memory note from that session also says the "global glass sidebar" in a handoff from another AI tool was a misread (the user meant the glass **scrollbar**), and lists deferred items: configurable category/search font sizes, widget snapping/centering. It also warns the glass-pill drag math is in element pixels and may be off inside the scaled page.

---

## 5. Open problems (reported by the user, unresolved)

1. **"Nothing appears when I first go in, and after a while it looks like this"** (shop page screenshot). Cause unknown; unclear whether live site or editor. First suspects: my `cacheSectionOffsets()` runs at load before `fitAll()`; loading-screen logic (`hideLoader`, `loading_min_seconds`). Needs the browser console (F12) output.
2. **Sidebar categories (All products / INTEERNEETS / C4PARS) and the search + sort bar look smaller than before.** Everything Claude changed was diffed against `6a20726` ignoring line endings: no change touches `.ish-side`, `.ish-bar`, shop settings, `fitStage`, or `content/*.json` values. Cause not found. Sizes are controlled by the editor's Shop panel ("Categories sidebar", "Search & sort bar") and `settings.json` `shopify_style` (`side_size`, etc.). Fast test: `npx wrangler rollback 49cc9048-9de3-4ab2-8e3e-450f7cc2874e`, compare, then redeploy. The user also said "also in handoff", but no handoff in the project mentions this.
3. **Widget could not be dragged in the editor** (screenshot showed the placeholder widget selected, a text toolbar and the move handle). The `dmode` fix was committed but there is no confirmation it works.
4. **Not verified in a browser at all:** cart position versus the fixed 56px menu bar and on phones; size dropdown scrolling with the glass scrollbar; price changing per size on a product with different prices; widget code surviving Save and reload; image-link click behaviour on the live site.
5. Minor: the Studio "Embed / Widget" placeholder text says "click me, then use the </> Widget button"; the button now does fill the selected widget, but this flow has not been tried by hand.

---

## 6. Rules the user marked essential (also in CLAUDE.md and UPDATED_HANDOFF.md)

1. Edit the Desktop folder first, then copy to the git clone.
2. Bump `?v=` strings for any edited JS in **both** `index.html` and `admin/index.html`.
3. In the editor canvas, children of `.custom-widget-block` need `pointer-events:none !important`.
4. Keep the `ensureExtraTools` IIFE chaining when adding GrapesJS toolbar buttons.
5. Verification checklist after changes: files edited as intended, versions bumped, cart top-right and visible, dynamic price works, widget drags in the editor, no console errors, worker deploys cleanly.
6. Never overwrite `content/page-*.json` or `content/settings.json` (the live editor commits them to GitHub with `[skip ci]`).
7. Update `CLAUDE.md` and the handoff after any substantial UI change.
8. Ignore the "Biomolecular Structure Viewer" line at the end of `UPDATED_HANDOFF.md`; it is unrelated to this project.

## 7. What an agent needs to settle the open problems

- A real browser on the live site (or `npx wrangler dev` locally) with the console open. Items 1-4 in section 5 can only be settled by looking at the rendered page.
- For Claude's sandbox specifically: add the live site host, the GitHub hosts, and `pypi.org` / `files.pythonhosted.org` / `cdn.playwright.dev` to "Allowed egress hosts" (user menu, Inference configuration, Capabilities, General restrictions), click Apply Changes, restart. Pushing or deploying from the sandbox would additionally need repo-scoped GitHub and Worker-scoped Cloudflare tokens supplied outside the chat; never paste tokens into a conversation.
