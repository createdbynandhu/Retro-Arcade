# RETRO ARCADE V6.0 — Reimagined (test release)

This is the actual website source, rebuilt from the V5 Auto Storage package. It retains the previous Node/SQLite backend and local save database, and replaces the interface. It is a test release, not a verified production build. Do not delete your existing data or original repository until you have verified V6.

## Upgrade from V5 on mobile (GitHub → existing Render Web Service)

1. Save a backup of your current repository and persistent data first. Download and extract this ZIP. All 12 files are at the root; no folders or ROMs are included.
2. On GitHub, open the existing V5 repository. Use Add file → Upload files, select the extracted files (not the ZIP), and commit them to the existing branch. Replace matching files. If your Android file picker hides `.gitignore`, leave the existing one alone.
3. Open your existing Render **Web Service** (not Static Site). Keep the current environment variables, attached persistent disk and data directory unchanged. Runtime Node 22.16+, build `npm install --omit=dev`, start `npm start`, root directory blank. If auto-deploy is off, choose Manual Deploy → Deploy latest commit. You do not need a new service or publish directory.
4. After deploy, open `/health` on your service. It must return `{"ok":true,"engine":true}`. If `engine` is false, inspect the build log and npm installation; the JSNES package must be installed. Refresh your website (the service worker cache is versioned). Keep your previous V5 deployment for rollback.
5. Admin access remains `/admin` and uses your existing admin account. Existing server-side accounts and games persist only if the same database/data directory is retained. Do not change `APP_SECRET` during the upgrade: encrypted data depends on it. Change any previously shared temporary password using the admin password-change form. No secrets are bundled.

## New installation (only if needed)

Create a private GitHub repository and upload the extracted root files. Render New → Web Service, Node, commands as above. Set `NODE_VERSION=22.16.0`, `ADMIN_USERNAME=retroadmin`, a unique strong `ADMIN_PASSWORD` (15+ characters), a private randomly generated `APP_SECRET` (at least 32 bytes), `PUBLIC_REGISTRATION=false`. For persistent data, attach a disk and set `DATA_DIR=/var/data`. Free ephemeral hosting can lose uploads/accounts on restart. The included render.yaml Blueprint specifies a paid Starter service and disk; review cost before creating it. Set `RESEND_API_KEY` and `MAIL_FROM` only for configured verified email delivery. Keep `ENABLE_MULTIPLAYER` unset or false.

## Implemented in V6 source

- New Midnight visual theme, responsive library cards, search, favourites, recent games, local ROM library, resume and shuffle. Cards have original typographic placeholder artwork, not commercial covers. The server catalog starts empty on a fresh install. Local ROMs and downloaded public ROMs are saved to IndexedDB when storage allows.
- Dedicated viewport-filling game player (`#play` view), landscape/fullscreen request on supported mobile browsers, portrait fallback, small top controls, game-only canvas, pause overlay with audio/display/advanced settings. Original aspect ratio is the default; stretch is optional.
- Six inherited controller presets, movable individual buttons, size/opacity/shape/colour/visibility, visual preview, two saved layouts and keyboard profiles, keyboard remapping, A+B, turbo, multitouch, standard gamepad polling. The directional controls are individual buttons rather than a continuous analog joystick. In-game drag mode requires a loaded ROM.
- Quick Save and Quick Load use the selected slot, three manual slots, autosave on intentional exit, Continue playing restores that exit checkpoint if present. Screenshots, restart, optional rewind and speed modes retained. Auto-pause on background tab.
- Lightweight CSS page/card/menu/cartridge transitions, Smooth/Retro/Off and reduced-motion setting. No animated loading delay or continuous background animation during gameplay.
- Existing admin management, login, registration/OTP and account activity controls. Registration remains closed by default; existing prerequisites still apply. No password recovery. Multiplayer and voice UI hidden; API room endpoints disabled by default. Do not enable untested public online functionality.
- Original JSNES 1.2.1 dependency and AudioWorklet ring buffer retained; audio initialization guarded, frame pacing retained. FPS display reflects measured loop frames, not a performance guarantee.

## Verification performed

- Node syntax checks (app.js, server.mjs, audio.js, sw.js) and static HTML/JS ID checks.
- `npm test` passed: backend login/permissions, upload/delete, persistence, account activity, and inherited room API pairing with the explicit testing flag enabled.
- npm registry unavailable in creation environment (EAI_AGAIN), so JSNES could not be installed here. No package lock generated. Render must install the pinned dependency. Browser smoke test could not run because local navigation was blocked by environment policy. No real game or audio test was performed. The source is not claimed to be security audited or fully verified.

## Required device test before public release

1. Open on Android Chrome (and desktop). Upload a legally owned, compatible .nes ROM. Confirm launch, landscape/fullscreen fallback, no page navigation or scrolling while playing, Exit returns to library, and no clipped buttons. Use the fullscreen button if auto-request was blocked.
2. Play for 30 minutes; check audio, multitouch, turbo, A+B, movement and input release when backgrounded. Check the pause menu FPS/slow-frame indicator. Ensure background tab is paused and resume works. Test both portrait and landscape, and desktop keyboard remapping.
3. Customize each control and drag positions; confirm settings survive reload. Test all themes and reduced motion. Check save/load in all slots and Continue after intentional exit. Test offline local ROM play after a successful online load; browser caching/eviction restrictions apply.
4. Confirm admin login, game upload/hide/delete, ordinary account authorization, existing database persistence and backups. Keep public registration disabled until email delivery, recovery, privacy and security are reviewed.
5. If any regression occurs, redeploy the previous V5 commit. Do not remove or reset the storage directory.

## Deferred (not advertised as finished)

Real cover artwork management, cloud saves, per-game control profiles, thumbnails, player statistics, continuous eight-direction joystick, independent local 2P, full audio diagnostics, explicit offline pack download, boot/CRT power transition, online multiplayer/chat/voice and broader security/device testing. No bundled commercial ROMs; publish only games you have permission to distribute.
