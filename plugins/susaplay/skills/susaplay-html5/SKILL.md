---
name: susaplay-html5
description: Make an HTML5 game (plain JavaScript, Phaser, PixiJS, Three.js, a Vite or other web build) work on SusaPlay and publish it — loading the SusaPlay JS SDK, its modules (player, cloud saves, achievements, analytics, webhooks, ads, purchases), local test mode, relative build paths, and uploading the build. Use when the user's SusaPlay game is not a Unity project, or asks about the JS SDK or HTML5 builds.
---

# HTML5 games on SusaPlay

A SusaPlay game is either a Unity WebGL game or an HTML5 game. The developer picks the engine
when registering the game in the Developer Portal, and it cannot change later. An HTML5 game
takes HTML5 builds only; a Unity build sent to it is refused, and the other way round.

HTML5 games run on their own site (`susaplay-h5.web.app`), inside the SusaPlay page, the same
way Unity games do. Public and B2B (partner) distribution both work.

## Load the SDK

Load the script by its full URL, before the game's own script:

```html
<script src="https://susaplay-h5.web.app/sdk/v1/susaplay.js"></script>
<script type="module">
  await SusaPlay.init({ gameKey: "gk_..." });
  SusaPlay.setLoadingProgress(0.5);
  // load the game's assets
  SusaPlay.setLoadingProgress(1);
  SusaPlay.gameLoaded();
</script>
```

- The game key is in the Developer Portal. It is public and ships in the build. The developer
  API key never goes into game code.
- `init` resolves with the player: `mode` is `"authenticated"` or `"guest"`, plus `uid`,
  `displayName` and `gameId`.
- Call `gameLoaded()` when the player can play.
- `SusaPlay.isSimulated` is `true` in local test mode (below).

## Modules

| Module | Calls |
| --- | --- |
| `SusaPlay.auth` | `isGuest`, `isAuthenticated`, `uid`, `displayName`, `getSessionToken()` |
| `SusaPlay.cloudSave` | `save(slot, value)` resolves `{ success, version, error }`; `load(slot)` resolves `{ success, value, version, error }`. Any JSON value. |
| `SusaPlay.achievements` | `unlock(id)`, `increment(id, amount)`, `list()` |
| `SusaPlay.analytics` | `logEvent(name, params)`, `flush()`. Events are sent every 5 minutes and when the page hides. |
| `SusaPlay.webhooks` | `sendEvent(name, value, params)` |
| `SusaPlay.ads` | `showRewarded()`, `showInterstitial()` resolve `{ success, rewarded, coinsAwarded, reason }` |
| `SusaPlay.purchases` | `startDirectItemPurchase(itemId)`, `startWalletTopupPurchase(packId)`, `getStoreItems()`, `getInventory()`, `consumeItem(itemId)`, `getPlatformWallet()`, `spendPlatformWallet(itemId)`, `getTopupPacks()` |
| `SusaPlay.api` | Partner calls: `get(endpoint)`, `post(endpoint, data)` |
| `SusaPlay.backend` | Platform calls: `get(path)`, `post(path, body)` |

Also: `canExitToHost` and `exitToHost()` for a game embedded by a partner.

Guests have no saves, achievements or wallet: those calls fail with an authorization error.
Check `SusaPlay.auth.isGuest` before offering them. Achievements must be added in the Developer
Portal before `unlock` succeeds; an unknown ID answers 404. Coins and items are granted by the
server only, never by game code.

## Local test mode

Opened on its own (for example with `npm run dev`), the SDK answers locally: the player is a
guest, saves and achievements are kept in `localStorage`, rewarded ads always complete, and
purchases and partner calls fail with `LOCAL_MODE`. Nothing is sent to SusaPlay.

## Build

The build is served from `/games/<gameId>/builds/<version>/html5/`, not from the site root, so
every file must load by relative path.

- Vite: set `base: './'` in `vite.config`. Without it Vite writes `/assets/...` and the upload is
  refused.
- `index.html` must be at the root of the zip. One wrapping folder (such as `dist/`) is fine.
- Leave out source maps you do not want public, `.zip` files and other builds.

| Rule | Value |
| --- | --- |
| Entries in the zip (folders included) | 5,000 |
| One file, uncompressed | 200 MB |
| Whole archive, uncompressed | 1.5 GB |
| The zip itself | 500 MB |

Version numbers, review, preview links, retention and statuses work as for Unity builds; see
the `susaplay-publish` skill.

## With the SusaPlay MCP tools

1. `check_project` on the game's folder: it checks that `index.html` loads the SDK (JS001) and
   that the Vite config sets a relative base (JS002).
2. Build the game.
3. `inspect_build` with the build folder and `gameId`: index.html at the root (B001), no root
   paths (B020), the SDK script (B021), and not a Unity build (B022). Without an API key the
   tool cannot read the game's engine: pass `platform: "html5"` instead.
4. `get_game`, then `publish_build`. The tools read the game's engine and upload to the right lane.
5. `create_preview_link` to play the build before review.
