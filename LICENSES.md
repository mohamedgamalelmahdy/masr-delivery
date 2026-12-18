# Licenses — توصيل القاهرة (Cairo delivery)

## Third-party art

**Kenney — Racing Pack** (https://kenney.nl/assets/racing-pack)
License: CC0 1.0 Universal (public domain). No attribution required; credited here anyway.

Files used, copied into the page as base64 data URIs and drawn as sprites:

- Cars (top-down, `Cars/`): `car_red_1.png` (player), `car_yellow_1.png` (taxi),
  `car_blue_1.png`, `car_black_1.png`, `car_green_1.png` (traffic and parked cars)
- Characters (top-down, `Characters/`): `character_brown_red.png`,
  `character_black_blue.png`, `character_blonde_green.png`, `character_brown_white.png` (pedestrians)

Source mirror used for download: github.com/shorepine/kenney (a copy of the CC0 kenney.nl packs).

## Everything else

The city itself — roads, lane paint, crosswalks, curbs, paving, buildings, roofs,
walls, shop signs, palms, lamps, karts, bins — is drawn procedurally in code
(canvas 2D), not taken from any asset pack.

All sound is synthesised at runtime with the Web Audio API (engine, horn, chime,
payout jingle, crash). No audio files are shipped.

## Code

Ported from Mohamed's pygame prototype (his own code) and rebuilt for the browser.
