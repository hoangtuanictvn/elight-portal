# Elight Labs portal

Shared static website for all Elight Labs apps, deployed on Vercel from this repo
(project `elight-studio`, https://elightlabs.xyz). The apps no longer keep their own web
folders: edit pages here.

| Path | What |
| --- | --- |
| `/` | Elight Labs landing page: one card per app, each linking only to the app's own page |
| `/app-ads.txt` | AdMob authorized sellers, must stay at the domain root |
| `/privacy-policy.html` | Shared privacy policy for all apps (anchors `#elight-studio`, `#slomoly`, `#rabese`, `#maneki-dict`, `#simple-reader`, `#egg-island`, `#dumpcam`, `#mogen`, `#mecord`, `#crabcut`, `#travelrecap`); linked from Google Play, App Store and AdMob |
| `/privacy-policy-vi.html` | Vietnamese version |
| `/elight-studio/` | Elight Studio site: `index`, `support` |
| `/slomoly/` | Slomoly site: `index`, `support`, `terms` |
| `/rabese/` | Rabese site (vi + en): `index`, `support(-en)`, `terms(-en)` |
| `/maneki-dict/` | Maneki Dict (Japanese–Vietnamese dictionary, `com.deli.edu.quickdict`) intro site, Vietnamese: `index` (app details and screenshots), `support`, `terms`; privacy lives only in the shared policy |
| `/simple-reader/` | Simple Reader (PDF/DjVu reader, `com.delight.ereader`) site, English: `index`, `support`; privacy lives only in the shared policy |
| `/egg-island/` | Egg Island (merge puzzle game, `xyz.moonraise.eggisland`) site, English + `-vi`: `index`, `support`, `terms`, `delete-data` (Google Play data deletion URL). Its privacy section is the only one describing a leaderboard, analytics, purchases and iOS tracking |
| `/mogen/` | Mogen (SSH terminal client, iPhone + iPad, `xyz.moonraise.mogen`) site, English + `-vi`: `index`, `support`, `terms`; privacy at `/privacy-policy.html#mogen`. No ads, no analytics; credentials stay in the iOS Keychain |
| `/mecord/` | Mecord (offline AI meeting assistant, iPhone + Android, `xyz.moonraise.mecord` on both) site, English + `-vi`: `index`, `support`, `terms`; privacy at `/privacy-policy.html#mecord`. Free version shows AdMob ads (shared publisher) and uses UMP consent (plus ATT on iPhone); Pro via RevenueCat on iPhone, Google Play Billing directly on Android; recordings and AI stay on device |
| `/crabcut/` | Crabcut (background remover, layers and moving effects, iPhone, `xyz.moonraise.crabcut.app`) site, English + `-vi`: `index`, `support`, `terms`; privacy at `/privacy-policy.html#crabcut`. Not on the App Store yet (no store button). Free version shows AdMob ads (shared publisher) without tracking and a small watermark; Crabcut Pro removes both; photos and videos are edited on device |
| `/travelrecap/` | TravelRecap (animated 3D globe travel videos, iPhone, iOS 18+, `xyz.moonraise.travelrecap`, App Store id 6852163165) site, English + `-vi`: `index`, `support`, `terms`; privacy at `/privacy-policy.html#travelrecap`. Not on the App Store yet (no store button, "Coming soon" note). Free plan: opt-in AdMob rewarded ads (shared publisher, no tracking prompt) remove the "Made with TravelRecap" watermark; Pro via RevenueCat; trips stay on device, no analytics |
| `/brand/` | Brand guidelines: logo, colors, type, logo downloads |
| `/assets/` | Shared CSS/JS (`site.css`, `site.js`, landing-only `home.css`), Geist font, app icons, logo files in `assets/brand/` |

Every page exists in English (default URL) and Vietnamese (`-vi` suffix; Rabese support/terms use `-en` for English instead). The language link in the nav switches between them and the choice is remembered.

`vercel.json` redirects the old per-app privacy paths to the shared policy and serves
`/rabese/support` style URLs without `.html` (used inside the Rabese app).

Adding an app: add a card to `index.html` linking to `/<app>/`, a section to both privacy policies,
the `/<app>/` pages (store buttons, support and privacy links live there, not on the card), and its icon in `assets/`. Build the pages from the shared components in `assets/site.css`, copying an existing app (for example `maneki-dict/`) so every app page has the same layout. All apps share AdMob publisher `pub-3969854058386286`, so `app-ads.txt` stays as is; an app on a different publisher would need its own line.
