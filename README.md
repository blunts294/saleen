# Saleen

A one-file, ad-free movie/TV/games front end with a classroom disguise. This
release is the **v18 engine** (the build where playback and games worked) with
the **v21 Movies page** carried across: the featured banner, the tighter poster
grid, and the trimmed popular shelf.

## Links (v18)

- App: https://cdn.jsdelivr.net/gh/blunts294/saleen@v18.5/period3.svg
- Untagged: https://cdn.jsdelivr.net/gh/blunts294/saleen/period3.svg
- Class page: https://cdn.jsdelivr.net/gh/blunts294/saleen@v18.5/class.svg

Statically cuts files at about 64 KB and this build is 187 KB, so use jsDelivr
for the app.

## What is in this build

- **v18 playback and games, unchanged.** The mirrors, relay handling and the
  GN Math game loader are exactly the v18 code, because that is the version that
  worked.
- **Custom movie player.** Movies play through the site's own HLS resolver in a
  plain video element, with an in-app overlay instead of the native controls:
  back arrow, title, year, rating and ENGLISH at the top left, settings and
  picture-in-picture at the top centre, an ENGLISH badge at the top right, and
  play/pause, time, seek, volume, fullscreen and a menu along the bottom. Space,
  arrows, `F` and `M` work while it is open. No third-party embed and no ads.
- **v21 Movies page.** The first title is a featured banner with its poster,
  year and a Play button; below it is the denser poster grid.
- **Popular shelf.** Trending is the same 19 blockbusters and anime films that
  v21 pinned: Dune: Part Two, Oppenheimer, Barbie, Deadpool & Wolverine,
  Inside Out 2, The Batman, Top Gun: Maverick, Avatar: The Way of Water,
  Spider-Man: No Way Home, John Wick: Chapter 4, Guardians of the Galaxy
  Vol. 3, The Super Mario Bros. Movie, Spirited Away, Your Name., Mugen Train,
  Infinity Castle, A Silent Voice, Heroes Rising and The Last: Naruto the
  Movie. Popular, Top rated and search still show the full catalogue.
- **No Saleen mark.** The rail is just the wordmark; there is no logo tile.
- **No AI, Links or Music tabs.** The rail is Home, Games, Movies, TV and Cloak.
- **No appearance settings.** There is no colour or wallpaper picker.
- **Tab cloak.** The Cloak button swaps the tab for a plain Biology 3 class
  assignment and sets the tab title to `Biology 3 - Period 3`. Press `Esc` or
  **Return** to come back.

## Cloak

The cloak is a self-contained school page: blue header, assignment card, due
date, instructions and a Mark as done button. Nothing on it mentions Saleen.
It is not a separate file, so it works even if only the app is cached.

## Playback

Unchanged from v18: Saleen asks the catalogue for its HLS mirrors, decrypts
them, probes every mirror, and plays the first one that delivers a real video
fragment. English is preferred, then the original audio. A title with no
working mirror gets a clear message and a Try again button.

## Files

- `saleen.svg` / `period3.svg` - the app as a standalone SVG document.
- `class.svg` - the standalone class disguise page.
- `sw.js` / `bmworker.js` - the browser worker files.
- `wisp-server/` - the private relay and its start scripts.
