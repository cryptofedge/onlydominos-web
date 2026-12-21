# Maintaining onlydominos.com

This repo is the public website of **Only Dominos** (GitHub Pages, `CNAME` → onlydominos.com). Everything in it is public.
The game's source code lives in a separate private repo; only the finished build is copied in here.
Only Dominos was called *La Mesa del Dominó* until December 2026; the old site (repo `lamesadeldomino-web`,
lamesadeldomino.com) stays up only until the Play Store app opens onlydominos.com (see below).

## What lives where

| Thing | Where | In this repo? |
|---|---|---|
| Website, privacy page, Play Store art | this repo | yes |
| Game build players get (`/play/` and the password-protected `/demo/`) | `demo/app/` | yes (built copy only) |
| Game **source code** | private repo `cryptofedge/la-mesa-del-domino`, folder `game-web/` (its `README.md` explains the code) | **no** |
| Logo masters and the script that makes every icon from them | private repo, folder `branding/` | **no** |
| Online tables server (Cloudflare Worker `onlydominos-rooms`; deploy with `npm run deploy` after `npx wrangler login --device`) | private repo, folder `rooms-server/` | **no** |
| Android app project + `.aab` | `Downloads\lamesadeldomino-android\` | **no** |
| Play Store **upload key** + its passwords | `Documents\lamesadeldomino-keys\` | **never**: copy by USB / Drive only |

**The Play Store app still opens https://lamesadeldomino.com/play/** (package `com.lamesadeldomino.twa`). Until it is rebuilt to
open https://onlydominos.com/play/, every game build must be deployed to **both** sites; `npm run deploy:site` does that
when both folders are present. After the rebuilt app is live, the old site can forward to this one and be retired.

## Moving to a new computer

1. Copy `Documents\lamesadeldomino-keys\` and `Downloads\lamesadeldomino-android\` to the same paths on the new computer
   (USB or Google Drive, never GitHub). Without the key, no future Play update can be signed.
2. Install Git and Node.js (v20 or newer), then clone the game source, and the site(s) inside it
   (the deploy step expects `game-web/`, `onlydominos-web/` and, during the move, `website/` side by side):
   `git clone https://github.com/cryptofedge/la-mesa-del-domino.git LaMesaDelDomino`, then inside that folder
   `git clone https://github.com/cryptofedge/onlydominos-web.git onlydominos-web` and
   `git clone https://github.com/cryptofedge/lamesadeldomino-web.git website`
3. Set your Git name and email (commits so far are by `Eclat Universe <cryptofedge@gmail.com>`):
   `git config --global user.name "Eclat Universe"` and `git config --global user.email "cryptofedge@gmail.com"`

## Updating the game

Change the code in `game-web/src/` (the private repo), then from `game-web/`:

```
npm install            # first time only
npm run dev            # play it locally while you work (http://localhost:5173)
npm run check          # the game's self-checks: rules, layout, tilt, online sync…
npm run typecheck
npm run build
npm run deploy:site    # copies the build into <site>/demo/app and writes <site>/play/index.html, for each site folder present
```

`deploy:site` replaces the old build and refuses to finish if any third-party branding slipped into it.
Then test locally (any static server from `onlydominos-web/`, open `/play/`, play a hand, check the browser console),
commit and push the source in the private repo and the build in each site repo.
A live site updates about a minute after its repo is pushed; the Play Store app follows the site it opens.

## Logo and icons

The logo master is `branding/only-dominos-logo-4k.png` in the private repo (a double-six tile; keep it a double six).
`python branding/make_brand_assets.py onlydominos-web` rebuilds `assets/logo.png`, the favicons, the link-preview image,
the app icons and the Play feature graphic from it. Large images (site header, link preview, feature graphic) show the
whole logo; icons (favicon, iPhone bookmark icon, app and Play Store icons) show only the logo's double-six tile,
because the lettering can't be read that small. Don't crop or redraw the logo any other way.

## The site's look

Every page shares `assets/site.css`: the game's dark green floor and cream, Barlow Condensed headings in capitals,
square buttons, and one pale green highlight (`--mint`, from the table rim). Each page keeps only its own layout in a
short `<style>` block. Change colours and type in `site.css`, not page by page.

## Game rules (as built in October 2026)

- Pase corrido **+25**: you play, the other three (partner included) pass, and you can still play. Not on a tranque.
- Pase de salida **+25**: the tile that opens the hand makes the next player pass and the opener's partner plays. If the
  partner passes too it is worth nothing (all three passing is one pase corrido). Pairs only, Latino only.
- Me acuesto **+50**: going out with a double (including the double blank). No official rulebook defines it; this
  interpretation comes from *acostarse* = playing a double. Change it in `src/rules.ts` if the table plays it differently.
- Capicúa **+25**: going out with a non-double that fits both open ends.
- A bonus that reaches 200 wins the match right away. Values are constants at the top of `src/rules.ts`.

### Testing bonuses without waiting for them

In a running solo match, the browser console can set up any position:

```js
// your last tile 2-5, open ends 2 and 5 → capicúa
__mesaSetup({hands:[['2-5'],['6-6','1-1'],['4-4','0-1'],['0-0','1-4']], chain:[['2-3',2,3,3],['3-5',3,5,1]], turn:0, scores:[0,0]})
```

`chain` entries are `[tile, leftEnd, rightEnd, seat]`. Seat 0 is you, 2 is your partner. Vibration only fires on phones.

## The shop (`/tienda/`)

`tienda/index.html` is the merch page. The merch itself is made, sold and shipped by **Printify** (print-on-demand, its free
Pop-Up Store); this site only describes it and links to it. Printify's catalog has t-shirts, hats, shot glasses, glasses and
Bluetooth speakers; custom domino sets and domino tables are not on Printify, so the page marks them "Más adelante".

- **Opening the store:** in Printify, Sales channels → Pop-Up Store, copy the store's link and put it in `STORE_URL` near the
  bottom of `tienda/index.html`. With it empty, the button says "Avísame cuando abra" and leads to the email form
  (it goes to the same Formspree inbox as the home page, subject "Avísame - Tienda Only Dominos"); once it is set, the button
  says "Ir a la tienda" and the form disappears.
- Payments, addresses and shipping happen on Printify, never on this site; the privacy page's "La tienda" section says so.
  Keep it true if the shop ever moves (for example to Shopify).
- The game itself stays free with no purchases. The **web** game links the shop: a "Tienda" button on the front page and in
  the lobby, and a bag icon at the table (`game-web/src/shop.ts`, same `STORE_URL`). It never shows inside the Play Store
  app (a TWA, spotted by its `android-app://` referrer) or on the old site; update the Play Store declarations before
  ever showing it there.
