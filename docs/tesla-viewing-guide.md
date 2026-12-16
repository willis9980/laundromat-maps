# Viewing bot outputs in the Tesla browser

*Setup guide for Chad Willis · written Wed Dec 16, 2026 · for the 2026 Model Y "Ruby"*

**Open this guide in the car:** https://willis9980.github.io/laundromat-maps/guide/

---

## The short version

1. **Public stuff** (guides, general research, maps with no private numbers) goes on **GitHub Pages** in the public repo \`willis9980/laundromat-maps\`. It needs no login, so it opens reliably in the car. This is where the trade-area map already lives: https://willis9980.github.io/laundromat-maps/
2. **Laundromat deal numbers** (asking prices you're tracking, offers, financials, seller details) go on a **separate, protected site**: a Cloudflare Pages project locked with **Cloudflare Access**, which emails you a one-time PIN. Until that's set up, keep deal numbers off the web.
3. **ReincarnAtIon personal material** (family voice samples, likeness, personal data about your father or family) **never goes on a public web host**, not even behind a password or at a hard-to-guess link. Keep it on your PC, OneDrive, or a private repo that you view on your phone or PC.
4. Every page gets a **short, predictable address** ending in a folder name, e.g. \`…/laundromat/trade-area-map/\`, and a **hub page** that lists everything so you only have to type or bookmark one address.
5. Deliver **HTML pages and reasonably sized JPG/PNG images**. Avoid PDFs, downloads, and anything that needs a sign-in popup.

> **Heads-up about the current map.** The live map at https://willis9980.github.io/laundromat-maps/ is in a **public** repo. Anyone who finds the link can open it. The page includes public listing prices for stores that are for sale (e.g. "for sale $…") and "DEAL TARGET" notes. If you consider that sensitive, move the map to the protected site described in section 4. Nothing was changed on the map for this guide.

---

## 1. Which hosting to use

### Options compared

| Option | Cost | Private? | Works in the Tesla browser? | Verdict |
|---|---|---|---|---|
| **GitHub Pages, public repo** | Free | **No.** Anyone with the link can view it, and the repo files are public too. | **Yes.** Plain HTTPS pages with no login. | **Use for non-sensitive outputs.** Already working. |
| GitHub Pages, private repo | Needs a paid plan (Pro or higher) to publish Pages from a private repo | **Still public.** A private repo's Pages site is public unless it's *privately published*, and that needs GitHub Enterprise Cloud for an organization ([GitHub docs](https://docs.github.com/en/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site), [Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)). | Yes, because it's public anyway. | **Don't bother.** You pay and get no privacy. |
| github.com pages that need a login (private repo file view, gists on a private account) | – | Yes | **Poor.** You'd have to sign in to GitHub on the car screen. | Avoid. |
| **Cloudflare Pages + Cloudflare Access (email one-time PIN)** | Free for small use (Access free tier covers up to 50 users) | **Yes.** The server checks access before sending any file. | Good. It's a normal web form: type your email, get a 6-digit code by email, type it in. No popup windows. | **Use for deal numbers.** |
| Netlify password protection | Paid (Pro plans; not on free plans) ([Netlify docs](https://docs.netlify.com/manage/security/secure-access-to-sites/password-protection/)) | Yes, with a shared password | Good. A simple password prompt. | Fine, but it costs money. Cloudflare Access is free. |
| StatiCrypt (password-encrypts an HTML file, which then decrypts in the browser) | Free, open source ([GitHub](https://github.com/robinmoisson/staticrypt)) | Partly. Only the HTML is encrypted. Separate image or data files next to it are **not** encrypted unless they're embedded in the page. The encrypted file can be downloaded and attacked offline, so it needs a long password. | Probably yes (it uses standard browser crypto), but **unverified** on the Tesla. | OK as a light lock for mildly sensitive pages. Not for anything truly private. |
| Hard-to-guess ("secret") URLs | Free | **No, not really.** The link leaks through browser history, bookmarks, shared messages, and referrers. The Tesla keeps browsing history. | Yes | Only as an extra layer, never as the only protection. |
| Plain static hosts (Surge, tiiny.host, file hosts, paste sites) | Free or paid | Usually public; some are temporary | Usually yes | No advantage over GitHub Pages, and links can expire. |

### Recommendation

- **Public tier:** GitHub Pages on \`willis9980/laundromat-maps\` (keep the name and the map's address as they are; see section 3).
- **Protected tier:** a Cloudflare Pages project, e.g. \`chad-private\`, giving \`https://chad-private.pages.dev\`, with Cloudflare Access turned on for **every** address of the project and an allow-list containing only your email. You sign in with a one-time PIN sent to your email ([Cloudflare OTP docs](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/)). The PIN expires after 10 minutes.
  - Careful: in Cloudflare Pages, the "Enable access policy" switch protects only the *preview* addresses. The main \`<project>.pages.dev\` address has to be covered separately, so test every address afterwards ([walkthrough](https://revdoku.com/blog/how-to-password-protect-a-cloudflare-pages-site/)).
- **Never-online tier:** ReincarnAtIon personal data stays off the web (section 4).

Why not passwords or logins in the car? Typing on the Tesla's on-screen keyboard is slow, and owners report that the keyboard sometimes loses special characters until the screen is restarted, and that there's no copy and paste ([Tesla Motors Club](https://teslamotorsclub.com/tmc/threads/no-way-to-enter-an-email-address-in-the-browser.339349/)). One owner reported that the browser saved login names but not passwords ([TMC](https://teslamotorsclub.com/tmc/threads/can-the-in-car-browser-save-passwords.46284/)). So prefer pages that need no sign-in. If a sign-in is unavoidable, a typed email code is easier than an OAuth or SSO popup.

---

## 2. Step-by-step on your Windows PC

### A. The public site (already done)

The public site already exists, so you don't need to create anything:

- Repo: https://github.com/willis9980/laundromat-maps (public)
- Site: https://willis9980.github.io/laundromat-maps/ (Pages publishes from the \`main\` branch, root folder)
- The trade-area map is the home page (\`index.html\`).

To look at or add files yourself:

1. Go to https://github.com/willis9980/laundromat-maps and sign in.
2. To add a file, click **Add file → Upload files**, drag the file in, and click **Commit changes**.
3. Wait 1–2 minutes, then open the matching address (section 3). If you still see the old version, refresh. GitHub Pages tells browsers to cache pages for up to 10 minutes.

If you ever want a fresh public repo, for reference: **New repository → name it → Public → Create**, then **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**. Your private repo \`SchoolNavigator\` is unrelated and should stay private and untouched.

### B. The protected site for deal numbers (optional, about 20 minutes)

1. Create a free Cloudflare account at https://dash.cloudflare.com.
2. In the dashboard, go to **Workers & Pages → Create → Pages → Upload assets** (direct upload, no Git needed). Name the project, e.g. \`chad-private\`.
3. Upload a folder containing an \`index.html\` (a simple list of your private pages). Cloudflare gives you \`https://chad-private.pages.dev\`.
4. Turn on protection: open the project → **Settings → General → Enable access policy**. Then open **Manage Access policy** (Zero Trust dashboard) and set the policy to **Allow** only emails equal to your own address (e.g. your Gmail), with the login method **One-time PIN**.
5. Make sure the **production** address \`chad-private.pages.dev\` is covered too, not just previews. In Access → Applications, edit the app's hostname and remove the \`*\` wildcard if it's there (see the [walkthrough](https://revdoku.com/blog/how-to-password-protect-a-cloudflare-pages-site/)).
6. Test it: open the address in a private/incognito window on your PC. You should get the Cloudflare email-code page. Enter your email, get the code, and confirm the page opens. Also try a direct image link; it should ask for the code too.
7. In the car (parked), open the same address, type your email, read the code on your phone, and type it in.

To add files later, go to the Pages project → **Create deployment → Upload**, or have a bot upload with Cloudflare's command-line tool (\`wrangler pages deploy\`) using a token you create. Don't paste tokens into pages.

---

## 3. Folder and naming convention

### Rules

- **Lowercase, hyphens, no spaces:** \`trade-area-map\`, not \`Trade Area Map\`.
- **Every deliverable is a folder with an \`index.html\`.** Then the address can end in \`/\` and you don't need to type \`.html\`.
- **Stable "latest" path + versioned copies.** The folder's \`index.html\` is always the latest version. Older versions are kept beside it as \`v1.html\`, \`v2.html\`, and so on.
- **Two levels:** \`<topic>/<item>/\`. Topics: \`laundromat\`, \`guides\`, \`reports\`, \`dashboards\`.
- **Images:** put them in the same folder as the page and use relative links (\`trade_area_map_v2.jpg\`). Keep each image under about 2 MB where possible; use JPG for photos and map exports.
- **A hub page** lists everything with big tap targets.

### Layout: public site (\`willis9980/laundromat-maps\`)

\`\`\`
laundromat-maps/
├─ index.html                      ← the trade-area map (existing; don't move it)
├─ trade_area_map_v1.jpg           ← existing
├─ trade_area_map_v1_hotspots.jpg  ← existing
├─ hub/index.html                  ← list of everything (public + links to private site)
├─ guide/index.html                ← this guide (rendered)
├─ docs/tesla-viewing-guide.md     ← this guide (markdown source)
└─ laundromat/
   └─ trade-area-map/
      ├─ index.html                ← stable "latest" map (copy of the newest version)
      ├─ v1.html                   ← version 1
      └─ v1.jpg, v1_hotspots.jpg
\`\`\`

The map stays at the root so **https://willis9980.github.io/laundromat-maps/ keeps working**. When a new map version is made, the bot can also publish it under \`laundromat/trade-area-map/\` without touching the root.

### Addresses

| Say… | Opens |
|---|---|
| "pull up the hub" / "show me everything" | https://willis9980.github.io/laundromat-maps/hub/ |
| "pull up the map" | https://willis9980.github.io/laundromat-maps/ (existing) or https://willis9980.github.io/laundromat-maps/laundromat/trade-area-map/ (stable latest, once published there) |
| "show map version 1" | https://willis9980.github.io/laundromat-maps/laundromat/trade-area-map/v1.html |
| "open the Tesla guide" | https://willis9980.github.io/laundromat-maps/guide/ |
| "pull up the deal sheet" (protected) | https://chad-private.pages.dev/laundromat/deal-sheet/ |

Pattern: \`https://willis9980.github.io/laundromat-maps/<topic>/<item>/\` for public items and \`https://chad-private.pages.dev/<topic>/<item>/\` for protected items.

### Tip for the car

Bookmark the hub page in the Tesla browser. Since the 2026.26 update, bookmarks sync across Teslas on the same Tesla Profile, and frequently visited sites appear on the browser's start screen ([Not a Tesla App](https://www.notateslaapp.com/news/4621/tesla-adds-bookmark-syncing-larger-content-full-screen-video-and-camera-support-to-browser-in-202626-update)). After that, "pull up the map" is two taps: hub, then map. Typing is the slow part, and the browser remembers addresses you've typed before ([Tesktop](https://tesktop.com/blog/tesla-browser-guide/)).

### Rules for bots

- Publish only to the tier that matches the content (section 4).
- Never overwrite or move the root \`index.html\` map unless asked.
- Add a \`.nojekyll\` file (already present) so Pages serves files as they are. Because of that, markdown files are **not** turned into web pages, so every markdown deliverable also needs an HTML version (like \`guide/index.html\`).
- After publishing, check that the address returns HTTP 200, and give Chad the exact address.

---

## 4. Public vs protected vs never online

| Content | Examples | Where it goes |
|---|---|---|
| **Public (non-sensitive)** | This guide, general how-tos, public market research, maps built only from public data with no deal notes | Public GitHub Pages: \`willis9980.github.io/laundromat-maps/…\` |
| **Protected (business-sensitive)** | Deal numbers: asking prices you're negotiating, offers, seller names and contacts, revenue and expense figures, financial models, lease terms, loan details | Cloudflare Pages + Access (email PIN). Until that's set up: keep it on your PC/OneDrive, or view it on your phone. |
| **Never web-hosted** | ReincarnAtIon: family voice samples and voice clones, likeness images or 3D models, personal history, health, or family details about your father or relatives; also passwords, account numbers, IDs | Only on your PC, OneDrive, or a private repo. View on the PC or phone, not through a public link. |

Notes:

- **A public repo is public even if nobody links to it.** Search engines and scanners can find it. Deleting a file later doesn't remove it from the git history.
- **Passwords and unguessable links are not enough for ReincarnAtIon material.** Voice and likeness data can't be "un-leaked".
- If a deliverable mixes public and sensitive parts, publish a public version without the sensitive parts and put the full version on the protected site.

---

## 5. What the Tesla browser can and can't do

Sources are linked. **Unverified** means I couldn't confirm it from a reliable source.

| Topic | What we know | Source |
|---|---|---|
| Engine | Chromium-based, so normal modern websites and web apps work. The 2026.26 Summer Update moved it to Chromium 148 and changed the default zoom/pixel density. | [Tesktop](https://tesktop.com/blog/tesla-browser-guide/), [codriver](https://codriver.io/guides/tesla-browser-summer-2026-update) |
| Parked vs driving | Browsing and video are meant for when the car is parked; expect them to pause or close when you shift out of Park. Plan to view pages while parked or charging. | [Tesktop](https://tesktop.com/blog/tesla-browser-guide/) |
| Internet | Needs Premium Connectivity for the car's cellular data, or Wi-Fi / a phone hotspot. | [EV Speedy, citing Tesla](https://www.evspeedy.com/tesla-browser/) |
| Local files (\`file://\`, USB) | No file access: you can't open files from a USB drive in the browser. So a file saved on a USB stick or on your PC can't be opened directly; it has to be on a web address. Whether typing \`file://\` does anything is **unverified**, but it doesn't matter because there's nothing to open. | [Tesktop](https://tesktop.com/blog/tesla-browser-guide/) |
| Downloads | No downloads. Pages must show content directly, not offer a file to save. | [Tesktop](https://tesktop.com/blog/tesla-browser-guide/), [iCar](https://geticar.com/guides/tesla-browser) |
| PDFs | **Unverified.** I found no reliable statement either way. Since downloads don't work, deliver reports as HTML pages (plus images) rather than PDFs. | – |
| Extensions | None. | [Tesktop](https://tesktop.com/blog/tesla-browser-guide/) |
| Popups / sign-ins | Popup and OAuth/SSO behavior is **unverified**. Keyboard problems when signing in are reported (special characters missing until restart; no copy and paste). Avoid pages that need popups or sign-in. | [TMC](https://teslamotorsclub.com/tmc/threads/no-way-to-enter-an-email-address-in-the-browser.339349/) |
| Video | Video plays while parked and pauses when leaving Park. Some streaming sites now open full screen. Not needed for maps and reports. | [DriveWatch](https://drivewatch.app/blog/how-to-watch-youtube-in-a-tesla/), [Not a Tesla App](https://www.notateslaapp.com/news/4621/tesla-adds-bookmark-syncing-larger-content-full-screen-video-and-camera-support-to-browser-in-202626-update) |
| Memory / large pages | Owners report the browser crashing on sites with large content. Exact memory limits are **unverified**. Keep images moderate (the map's original PNGs were 4.6 MB and 6.5 MB; the published JPGs are about 0.9 MB and 1.3 MB). If a page freezes, close and reopen the browser. | [TMC](https://teslamotorsclub.com/tmc/threads/no-way-to-enter-an-email-address-in-the-browser.339349/), [Tesktop](https://tesktop.com/blog/tesla-browser-guide/) |
| Cookies / logins | One source says sites you signed in to stay signed in between drives. Another owner said passwords aren't saved. Treat as **partly verified**: don't rely on staying signed in. | [iCar](https://geticar.com/guides/tesla-browser), [TMC](https://teslamotorsclub.com/tmc/threads/can-the-in-car-browser-save-passwords.46284/) |
| History / bookmarks | Browsing history and autocomplete exist (clear with Controls → Service → Delete Browser Data). Bookmarks sync with your Tesla Profile (2026.26). | [Not a Tesla App (2022 features)](https://www.notateslaapp.com/news/745/tesla-updates-its-browser-with-autocomplete-browsing-history-and-more), [Not a Tesla App (2026.26)](https://www.notateslaapp.com/news/4621/tesla-adds-bookmark-syncing-larger-content-full-screen-video-and-camera-support-to-browser-in-202626-update) |
| Zoom | No manual zoom setting; pinch-to-zoom works on most pages. 2026.26 made the default zoom larger, which can switch responsive sites to a tablet/mobile layout. | [Not a Tesla App](https://www.notateslaapp.com/news/4621/tesla-adds-bookmark-syncing-larger-content-full-screen-video-and-camera-support-to-browser-in-202626-update), [Tesktop](https://tesktop.com/blog/tesla-browser-guide/) |
| Screen | Large center touchscreen (the new Model Y has a 16-inch screen). Use big text and big buttons. | [Not a Tesla App](https://www.notateslaapp.com/news/4254/all-tesla-model-ys-now-get-black-headliner-16-inch-screen) |
| Blocking | Since 2026.20 the browser can be blocked with parental controls. If it won't open, check that. | [codriver](https://codriver.io/guides/tesla-browser-summer-2026-update) |

I couldn't open Tesla's own owner's manual pages (the fetch failed), so the Tesla points above come from Tesla-focused publications and owner forums.

### Design tips for pages meant for the car

- One self-contained HTML page per deliverable; embed small data, link images relatively.
- Large fonts (18 px or more), large buttons and links (at least 44 px tall), high contrast.
- A "back to hub" link at the top of every page.
- Include a static image fallback next to interactive maps (the current map already links to a static map image and hot-spot close-ups).
- No downloads, no PDFs, no sign-in popups, no autoplaying video.

---

## Sources

- Tesktop, "The Tesla browser: what it can do and its limits" (updated Oct 17, 2026): https://tesktop.com/blog/tesla-browser-guide/
- codriver.io, "What Tesla's summer 2026 update means for browser apps": https://codriver.io/guides/tesla-browser-summer-2026-update
- Not a Tesla App, 2026.26 browser changes (Aug 27, 2026): https://www.notateslaapp.com/news/4621/tesla-adds-bookmark-syncing-larger-content-full-screen-video-and-camera-support-to-browser-in-202626-update
- Not a Tesla App, browser autocomplete and history: https://www.notateslaapp.com/news/745/tesla-updates-its-browser-with-autocomplete-browsing-history-and-more
- iCar for Tesla, browser guide: https://geticar.com/guides/tesla-browser
- EV Speedy, Tesla browser speed and connectivity (updated Nov 25, 2026): https://www.evspeedy.com/tesla-browser/
- DriveWatch, watching YouTube in a Tesla (Nov 16, 2026): https://drivewatch.app/blog/how-to-watch-youtube-in-a-tesla/
- Tesla Motors Club, keyboard/crash reports: https://teslamotorsclub.com/tmc/threads/no-way-to-enter-an-email-address-in-the-browser.339349/
- Tesla Motors Club, saved passwords: https://teslamotorsclub.com/tmc/threads/can-the-in-car-browser-save-passwords.46284/
- GitHub Docs, Pages visibility: https://docs.github.com/en/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site
- GitHub Docs, Pages limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- Cloudflare Docs, Access one-time PIN: https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/
- Revdoku, protecting Cloudflare Pages with Access: https://revdoku.com/blog/how-to-password-protect-a-cloudflare-pages-site/
- Netlify Docs, password protection: https://docs.netlify.com/manage/security/secure-access-to-sites/password-protection/
- StatiCrypt: https://github.com/robinmoisson/staticrypt
