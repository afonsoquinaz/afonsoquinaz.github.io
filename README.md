# afonsoquinaz.github.io

Developer site root. Its main job: serve **`/app-ads.txt` at the root of the
domain**, which is where AdMob looks for it (for every app whose App Store
*Marketing URL* / developer website is `https://afonsoquinaz.github.io`).

- `https://afonsoquinaz.github.io/app-ads.txt` — `google.com, pub-1333522676196951, DIRECT, f08c47fec0942fa0`
  (one line covers all apps on the AdMob account: Kickoff Legends and DEADGRID)
- `https://afonsoquinaz.github.io/` — landing page linking each game's pages

Turn on: Settings → Pages → Deploy from branch `main`, `/ (root)`.
Then in App Store Connect set the app's **Marketing URL** to
`https://afonsoquinaz.github.io` and in AdMob press **app-ads.txt → Check for updates**
(verification can take up to 24 h).
