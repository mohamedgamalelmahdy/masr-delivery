# Store package

Everything the Play Console asks for, ready to upload.

| Item | File | Spec |
| --- | --- | --- |
| App icon | `graphics/icon-512.png` | 512x512 PNG, no transparency |
| Feature graphic | `graphics/feature-1024x500.png` | 1024x500 PNG |
| Phone screenshots | `shots/phone-1-race.png`, `phone-2-race.png`, `phone-3-menu.png` | 1080x1920 PNG (9:16) |
| Short + full description (AR) | `listing-ar.md` | short <= 80 chars, full <= 4000 |
| Short + full description (EN) | `listing-en.md` | same limits |
| Content rating answers | `content-rating.md` | IARC questionnaire crib sheet |
| Data safety answers | `data-safety.md` | Play Console Data safety section: no collection, no sharing, local-only saves |
| Privacy policy | `privacy.html` | publish at the same host as the game |

## Still to produce
- **APK / AAB.** Not built yet: this environment has no Android SDK. The build
  is a single-page web app, so the route is a Trusted Web Activity or a
  Capacitor wrapper around `index.html`, with the assets folder bundled for
  offline play. Needs a machine with the Android toolchain.
- **Icon at other densities** (48/72/96/144/192) for the APK itself; the store
  only needs the 512.
- **Screenshots for 7-inch and 10-inch tablets** if tablet support is claimed.
- **Refresh the phone screenshots.** The three in `shots/` predate the traffic, the crowd knots and the closed-body rivals, so they no longer show what the player sees.

## Rebuilding the graphics
The icon and feature graphic are drawn programmatically; ask the build agent for
the script if they need to change.
