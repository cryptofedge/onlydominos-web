# Only Dominos — Google Play launch guide

> **Renamed in December 2026.** The game was *La Mesa del Dominó*; it is now **Only Dominos** (onlydominos.com).
> The app's package stays `com.lamesadeldomino.twa` — Google never lets a package name change, and a new one would be a
> new app that loses its testers. Nobody sees the package name. See *Renaming the app* below for what changes.

The Play Store app is a **Trusted Web Activity (TWA)**: a small Android app (`com.lamesadeldomino.twa`) that opens
https://lamesadeldomino.com/play/ full screen, with no browser bar. Game updates on the website reach the app instantly;
a new Android upload is only needed if the wrapper itself changes.

## What's already done

| Need | Where |
|---|---|
| Package name registered in Android developer verification | `com.lamesadeldomino.twa` (Registered, 3 keys) |
| App start page (ungated, landscape, full screen) | https://lamesadeldomino.com/play/ |
| Web app manifest (name, icons, colors) | `play/manifest.json` |
| Digital Asset Links (lets the app hide the browser bar) | https://lamesadeldomino.com/.well-known/assetlinks.json — new upload key `CD:82:3F:89:…:54:69:69` plus the original `18:48:74:1F:…:98:4E:AF` |
| **Android app, ready to upload** (built 2026-10-18 with Bubblewrap 1.27) | `Downloads\lamesadeldomino-android\app-release-bundle.aab` — version code 2, version 1.0.0, targets Android 16 (API 36), runs on Android 7.0+ |
| Privacy policy URL | https://lamesadeldomino.com/privacy.html |
| Play icon 512×512 (the logo's double-six tile; the store shows the name next to it) | `assets/playstore/icon-512.png` |
| Feature graphic 1024×500 (Only Dominos logo) | `assets/playstore/feature-graphic.png` |
| 4 screenshots, 1920×1080 (the app runs in landscape) | `assets/playstore/screenshot-1-mesa.jpg`, `-2-inicio.jpg`, `-3-victoria.jpg`, `-4-registro.jpg` (real captures of the green and cream game, 2026-12-10) |

Checked on 2026-10-16 in the live game: guest entry works, the profile is saved only on the device,
there are no ads and no purchases, and the online-tables screen says *"Las mesas en línea no están disponibles en esta copia
del juego"* — so the app is single-player against the computer.

## The Android app and its key (on this PC — never on GitHub)

The original Oct 8 build and its key stayed on another computer, so the app was rebuilt here on 2026-10-18 with a **new upload key**:

- App project and output: `C:\Users\FELLITO\Downloads\lamesadeldomino-android\`
  - `app-release-bundle.aab` — **the file you upload to Google Play**
  - `app-release-signed.apk` — for installing on your own Android phone to try it
  - `twa-manifest.json` — the app's settings (name, icon, colors, start page)
- Upload key: `C:\Users\FELLITO\Documents\lamesadeldomino-keys\lamesadeldomino-upload.keystore`
- Its alias, password and fingerprint: `signing-key-info.txt` in the same folder

New upload-key SHA-256: `CD:82:3F:89:72:8A:10:15:94:DE:79:6B:CD:D3:9F:15:07:63:32:AC:90:C3:64:D2:0F:E5:F5:54:FF:54:69:69`

**Back up the `lamesadeldomino-keys` folder in two places (Google Drive + USB) and never share it.** Every future update must be
signed with this key. If the old Oct 8 files turn up later, keep them too, but use this new key for Play.
Build tools live in `C:\Users\FELLITO\.bubblewrap` (Java 17, Android SDK, Bubblewrap). AVG Antivirus inspects HTTPS here, so
Java needs `JAVA_TOOL_OPTIONS=-Djavax.net.ssl.trustStoreType=Windows-ROOT` to download anything.

## Steps in Play Console (only you can do these)

1. **Create the app** — Play Console → *Create app*: name **Only Dominos**, default language **Español (Estados Unidos)** or
   **Español (Latinoamérica)**, **Game**, **Free**. (The developer name on the listing is the same as Cindy Career Copilot's —
   both apps are in the same developer account.)
2. **Closed testing → Create release** → accept **Play App Signing** → upload `Downloads\lamesadeldomino-android\app-release-bundle.aab`
   → release notes → save. (If Play says the upload key doesn't match, an older build was uploaded before: *App integrity →
   Request upload key reset*, and give Google the new key's certificate — ask me to export it.)
3. **Testers**: add an email list with **12 or more Google accounts** (the same people testing Cindy can test this too) → roll out.
4. **Send me Google's app-signing fingerprint**: *Test and release → App integrity → App signing* → copy the
   **App signing key certificate → SHA-256**. It must be added to `assetlinks.json` next to the upload key, or the installed
   app will show a browser address bar. (I add it and publish the site; it takes a minute.)
5. **Fill in App content** using the answers below, then the **Store listing** with the text below.
6. Install from the testers' link on a real Android phone: it should open full screen in landscape, with no address bar.
7. Keep the 12+ testers opted in for **14 days in a row** → Dashboard → **Apply for production access** → promote the release.

## Store listing copy (paste-ready)

**App name (≤30):** Only Dominos

**Short description (≤80):**
Dominó por parejas con tus reglas: Latino o Clásico. Sin apuestas ni anuncios.

**Full description (≤4000):**
```
Only Dominos — donde se demuestra quién sabe jugar.

Dominó por parejas, en una mesa de madera como la ves desde tu silla, con fichas negras grandes y claras. Tú eliges las reglas.

TUS REGLAS
• Por parejas, o todos contra todos: cada quien juega por su cuenta contra la computadora
• Modo Latino, con bonos: pase corrido (25), pase de salida (25), me acuesto (50) y capicúa (25)
• Modo Clásico: solo cuentan los puntos
• Tranque por pareja o individual
• Juega a 100, 150 o 200 puntos
• El doble seis abre la primera mano; después sale la pareja ganadora
• La línea de fichas se acerca sola para que siempre veas cada punto
• La primera pareja en llegar a la meta gana

JUEGA EN PAREJA
• Tú y tu compañera contra dos rivales de la computadora
• Elige rivales Fácil, Normal o Difícil: desde los que juegan suelto hasta los que cuentan los pases y piensan varias jugadas
• Pistas en tu turno cuando las necesites

TU PERFIL
• Tu foto en la mesa: un retrato pintado, o tus iniciales
• Tus números: partidas, ganadas, rachas, capicúas y tranques

SIN APUESTAS, SIN ANUNCIOS, SIN COMPRAS
Nada se compra y nada tiene valor monetario real. No necesitas crear una cuenta: tu perfil se guarda solo en tu teléfono.

En español e inglés.

Powered by Mela Group & Eclat Universe · © 2026 Only Dominos
```

English listing (optional, add as a translation):
- Short: `Partnership dominoes with your rules: Latin or Classic. No wagers, no ads.`
- Full: translate the above, keeping the same facts. Don't add online play, tournaments or spectator mode — they aren't in this copy of the game, and Google checks listings against the app.

**Category:** Games → Board · **Tags:** dominoes, board game, card & board
**Contact email:** an inbox you check (required) · **Website:** https://onlydominos.com
**Privacy policy:** https://onlydominos.com/privacy.html (the old address keeps working until the old site is retired)

## App content — what to answer (be honest; Google checks)

- **Privacy policy:** https://onlydominos.com/privacy.html
- **Ads:** No ads.
- **App access:** All functionality is available without special access (players can enter as a guest).
- **Target audience:** **18 and over** is still the answer with the fewest review questions. 13+ is now reasonable too: there
  are no chips, coins or casino looks any more, just dominoes on a table.
- **Content rating (IARC), category Game:** no violence, no sexual content, no bad language, no drugs.
  *Simulated gambling:* **No** — there are no casino games, no chips and no betting. *Users interact / chat:* **No** (online tables are off in this copy). *Shares location:* No.
  *Digital purchases:* No.
- **Data safety:** **No data collected and no data shared.** The nickname, local password, photo painting and progress stay in the
  phone's own storage and are never sent to a server. No ads, no analytics, no payments.
- **Account creation / deletion:** the game makes a *local profile on the phone*, not an online account — answer that users
  can't create an account.
- **Government, financial, health, news apps:** No.

## Online tables (on at onlydominos.com since 2026-12-08)

Private online tables are **on at https://onlydominos.com/play/**: the room server (Cloudflare Worker `onlydominos-rooms`, source in
the private repo's `rooms-server/`) went live on 2026-12-08. Tables are private only: you open one and share its code or link; there
are no public tables with strangers. Empty seats are played by the computer. **The current Play app (version 3) opens
lamesadeldomino.com, which keeps the build with online tables off**, so the answers above stay true for it. **Version 4, which
opens onlydominos.com, turns online tables on for app players**, so update the answers below in the same release as version 4.
Their table chat is built to keep things friendly:

- **No voice.** Voice chat is switched off (`VOICE_ENABLED = false` in `game-web/src/chat-guard.ts`); players use quick phrases and
  typed messages only.
- **Word filter** (Spanish, Latin American slang and English): insults, slurs, sexual words and threats are covered with •••, and so
  are links, e-mails, @handles, phone numbers and "add me on WhatsApp/Instagram" names. It runs on the sender's phone **and again
  on every receiver's**, so a modified copy of the game can't get around it. Rude nicknames show as "Jugador".
- **Slow mode:** one message every 3 seconds; anyone who floods the table (more than 5 messages in 10 seconds) is cut short.
- **Mute** (this table), **Block** (every table, saved on the player's device) and **Report** for each player, plus a switch to turn
  the chat off completely. A blocked player at your table brings up a notice offering to leave.
- **Reports** go to the site's Formspree form (the same inbox as the early-access list) with the reported player's name and room
  id, the reason, the table code, the time, the reporter's nickname and **that table's last 20 chat lines** (with the real words,
  so the report can be judged). Reporting also blocks the player.

### Version 4 is built (2026-12-09)

- **File to upload:** `C:\Users\Fellito Rodriguez\Downloads\onlydominos-android\app-release-bundle.aab`
  (`app-release-signed.apk` next to it is for trying on your own phone).
- Version code **4**, version name **1.1.0**, package `com.lamesadeldomino.twa`, name **Only Dominos**, opens
  `https://onlydominos.com/play/` in landscape.
- Signed with the same key as version 3: `lamesadeldomino-android-package-v3\signing.keystore`, alias `lamesadeldomino-release`,
  SHA-256 `18:48:74:1F:…:09:98:4E:AF`. Google's Digital Asset Links check for onlydominos.com returns *linked* for it.
- To build it again, run `build-signed.ps1` in that folder (it asks for the two passwords). Bubblewrap's Java is set to
  `C:/Users/Public/jdk17`, a link to `C:\Program Files\Microsoft\jdk-17…`: the signing step breaks on paths with spaces.

Upload it in Play Console to the same track as version 3: *Test and release → (your track) → Create new release* → upload the
`.aab` → paste the release notes → *Next* → *Save and publish*. Release notes (paste-ready):

```
<es-US>
Ahora somos Only Dominos: mesa de madera, fichas negras y un atril para cada jugador. Nuevo: mesas privadas en línea con amigos. Abre una mesa, comparte el código y jueguen por parejas. El chat tiene filtro de palabras, silenciar, bloquear y reportar.
</es-US>
<en-US>
We are now Only Dominos: a wooden table, black tiles and a rack for every player. New: private online tables with friends. Open a table, share the code and play in pairs. The chat has a word filter, mute, block and report.
</en-US>
```

With version 4, update all of these:
- *Users interact / chat:* **Yes** (text only, private tables with people who have the code, with the filter, mute, block and
  report described above).
- **Data safety:** list *Messages → other in-app messages* (chat lines and nicknames are sent to the other players at the table
  through the room server, and a report sends the last 20 lines to us by Formspree). No voice audio is collected.
- **`privacy.html`:** done on 2026-12-08 (section "Mesas en línea con amigos"); the Play listing's privacy URL should become
  https://onlydominos.com/privacy.html with version 4.
- **Store listing:** version 4 may mention private online tables with friends (the line above about not adding online play is
  only for version 3).
- **Target audience / content rating:** user-to-user chat with strangers usually means the 13+ answers need a second look; keep
  **18 and over** if in doubt.

## Renaming the app (La Mesa del Dominó → Only Dominos)

1. **Store listing** (Play Console → *Grow users → Store presence → Main store listing*): app name **Only Dominos**, the short
   and full descriptions above, the new icon, feature graphic and screenshots from `assets/playstore/`. Save → *Publishing
   overview* → send for review. Testers see the new name and art in the store; the app itself is unchanged.
2. **Android rebuild** (later; the icon is decided: the double-six tile, `icon-512.png` + `icon-512-maskable.png`): change `twa-manifest.json` → `name` and `launcherName` to *Only Dominos*,
   `host` to `onlydominos.com`, the icon URLs to `https://onlydominos.com/assets/playstore/…`; bump the version code; build and
   sign with the same upload key; upload to Closed testing. `assetlinks.json` is already on this site with the same fingerprints.
3. After the rebuilt app is live, point lamesadeldomino.com at onlydominos.com and retire the old site repo.

## Release checklist
- [x] Android app rebuilt with a new upload key (2026-10-18); new fingerprint added to `assetlinks.json`
- [ ] `Documents\lamesadeldomino-keys` backed up in two places
- [ ] App created in Play Console; `.aab` uploaded to Closed testing with Play App Signing
- [ ] Google's app-signing SHA-256 added to `assetlinks.json` and the site republished
- [ ] Installed from the testers' link: full screen, landscape, no address bar
- [x] Version 4 (opens onlydominos.com, online tables) built and signed with the version 3 key (2026-12-09)
- [ ] Version 4 uploaded, with Users interact, Data safety and the privacy URL updated in the same release
- [ ] App content forms and Store listing complete
- [ ] 12+ testers opted in for 14 days → apply for production access → promote the release
