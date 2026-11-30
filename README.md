# Saleen

A one-file, ad-free movie/TV/games front end with a classroom disguise. The
interface is plain HTML/CSS/JS, the player is native (HLS), and the browser tab
runs its own Scramjet engine through your Wisp relay.

## Links (v21)

Every link below serves the same build. If one host is blocked at school, try
the next.

**App (neutral filename `period3.svg`)**

- jsDelivr: https://cdn.jsdelivr.net/gh/blunts294/saleen@v21/period3.svg
- Untagged (always the newest build): https://cdn.jsdelivr.net/gh/blunts294/saleen/period3.svg

Statically cuts files off at about 64 KB, and this build is 206 KB, so its copy
of the app is incomplete. Use Statically only for the small class page:

**Class disguise page**

- jsDelivr: https://cdn.jsdelivr.net/gh/blunts294/saleen@v21/class.svg
- Statically: https://cdn.statically.io/gh/blunts294/saleen@v21/class.svg

Use the `@v21` form on Statically: its old `/gh/user/repo/branch/` address now
answers with a redirect to `http://`, which an https page blocks.

Older tags are offline; only `v21`, `v20` and `main` resolve.

## Your own relay (recommended)

The public relay cannot reach some TV stream hosts. The relay in `wisp-server/`
can, and the helper script gives you a public `wss://` link in one double-click:

1. Open `wisp-server/start-wisp.cmd`.
2. Wait for **Relay is live**.
3. Open the app link it prints. It ends in `?wisp=wss://...` and saves the relay
   on first load.

Keep the window open while watching. Each run prints a fresh link; the app also
remembers the last relay and falls back to the public one if it is offline.
The helper downloads Cloudflare's free `cloudflared` once (about 55 MB, no
account needed) and starts a quick tunnel to the relay on port 5001.

The relay has to be `wss://`. The CDN links are https pages, and a browser
refuses to open a plain `ws://` socket from one, so such a relay fails before it
sends a byte. v21 promotes a pasted `ws://` address to `wss://` for you, but the
link the helper prints is already the right one.

The relay is passed in the link, not typed into Settings. Settings is for the
look of the app and shows what is saved on the device.

## What is in v21

- **Films that actually open**: the player no longer accepts a challenge page or
  an HTML error body as if it were an HLS playlist. A source must return a real
  `#EXTM3U` manifest before it is used, which is what made "no English stream"
  stick on titles that had several working mirrors.
- **A backup player instead of a dead end**: if every mirror fails, the title is
  handed to the provider's own embedded player with a **Native** button to come
  back, so a film is never a one-way error screen.
- **Movies trimmed to the ones people watch**: the default shelf is now 19
  blockbusters and anime films. The live catalogue still fills the Popular, New
  and Anime rows, but a title now needs real votes before it appears, so the
  straight-to-video filler is gone.
- **A real Movies page**: the first title is a full-width featured banner with
  backdrop, year, rating and a Play button, then a dense poster grid. The header
  and filter chips were rebuilt to look like a streaming service, not a demo.
- **Saleen car mark**: the tile now carries a small side-profile Saleen-style
  car instead of the old S. It is inline SVG, so there is no extra request.
- **Less clutter**: the AI and Links tabs are gone from the rail. The app is
  Home, Games, Movies, TV and Settings.
- **Only games that start**: 21 catalogued ids that opened a blank frame or a
  vendor loading screen were removed. The bundled shelf is now 829 games and the
  live zones catalogue is no longer fetched, so the grid cannot repopulate with
  the broken ones.
- **TV episodes read as chapters**: the episode strip under the player is
  labelled and numbered, and picking one loads that episode in place.
- **Real browsing, not a reader**: every tab still runs Scramjet inside the app
  through your Wisp relay. TikTok, Instagram, Discord, Google and Wikipedia
  render their real pages, scripts and video feeds.
- **Nothing to block by name**: proxied addresses are base64url, so the path
  never contains `tiktok.com` or `youtube.com`. A filter sees one host: the CDN
  the app already came from.
- **Relay that connects**: a `ws://` relay pasted on an https page is promoted
  to `wss://` instead of failing as mixed content, and the page frame is granted
  fullscreen, autoplay, encrypted media and clipboard.
- **Long sessions stay smooth**: the level is capped to the player size, the
  buffer is bounded, and the blurred overlays go flat while the video is
  actually playing.
- **Picks up where it stopped**: the position of the film or episode is saved
  every few seconds and restored when the same title is opened again.
- **Saved progress**: game saves live in the app's own storage, keyed per game,
  and a **Continue** button opens the last game you played.
- **Harder to copy**: the shipped JavaScript is minified with mangled names, the
  right-click menu and the common source/devtools shortcuts are blocked, and the
  plain HTML build is not published.
- **School-safe links**: only the CDN hosts schools normally allow are listed.

## Known limits

- YouTube and ChatGPT load their shells but not their apps through most
  proxies. YouTube serves its "enable JavaScript" page and ChatGPT answers 403
  to relay IPs. That is the site rejecting the request, not the app; TikTok,
  Instagram and Discord do not.
- A few games in the catalogue are wrappers for a vendor runtime (YouTube
  Playables, Yandex Games, Poki). They need that vendor's SDK, so they can show
  their loading screen without ever starting. Others are full ports that pull
  100-300 MB before the first frame, which on a school Chromebook looks like a
  game that never starts. That is the game's own build, not the mirror; 2048,
  Snake and Breakout ship inside the app and always run.
- The school can still block the CDN host itself, and a self-hosted relay can
  be flagged. The codec keeps site names out of the address bar, but nothing can
  promise a network owner will not notice traffic.
- Closing a tab cannot be prevented. A page can ask for confirmation
  (`beforeunload`) when the person closes it, but a close issued by the browser
  or by classroom management software (Securly, GoGuardian, Lightspeed) is not
  something page JavaScript is allowed to see or refuse. What the app does
  instead is remember the playback position, so reopening the title continues
  from the same minute.

## Classroom disguise

- The tab title is `Biology 3 - Period 3`.
- Press `Esc` or `` ` `` to swap the whole app for a fake Biology class call;
  press again to come back.
- A 30x30 invisible button in the top-right corner does the same.
- `class.svg` is a standalone, convincing class call. Nothing on it mentions
  Saleen. To open the app from it, type `saleen` or press `\`. There is no
  visible button or hint.

## Playback

Saleen asks the catalogue provider for its HLS mirrors, decrypts them in the
page, probes every mirror at once through your relay, and plays the first one
that delivers a real video fragment. English is preferred, then the original
Japanese track, then anything else; a title whose only source is the original
audio says so over the picture instead of pretending it is a dub. A title with
no working mirror at all gets a clear message and a **Try again** button.

Because mirrors are shared between titles, one can hold a different film. The
catalogue's own runtime is fetched alongside the probe and a mirror whose
playlist length is clearly not that runtime is skipped without using up one of
the three tries, so the correct source still gets its turn.

## Files

- `saleen.svg` / `period3.svg` - the app as a standalone SVG document.
- `class.svg` - the classroom disguise page.
- `sw.js` - the page worker (Scramjet service worker).
- `bmworker.js` - the bare-mux transport worker.
- `wisp-server/` - the private relay, start scripts and deploy configs.

## Updating

Pinned links (`@v21`) never change. `@main` can take up to 12 hours at the edge.
Purge a file with:

`https://purge.jsdelivr.net/gh/blunts294/saleen@v21/period3.svg`
