# Data safety — Play Console answers

Play Console asks this section by section. These are the answers for «سباق القاهرة» as built.

## Does your app collect or share any of the required user data types?
**No.** Answer "No" to collection and "No" to sharing.

Why it holds:
- No account, no sign-in, no profile.
- No analytics, no crash reporting, no advertising SDK, no attribution SDK.
- No in-app purchases.
- Nothing is sent off the device. The game is a bundled web app; it does not call any server of ours.

## Data types (only if the form forces a per-type answer)
| Type | Collected | Shared | Notes |
| --- | --- | --- | --- |
| Location | No | No | Never requested |
| Personal info | No | No | No name, email, phone, ID |
| Financial info | No | No | No purchases |
| Health and fitness | No | No | |
| Messages | No | No | |
| Photos and videos | No | No | |
| Audio | No | No | |
| Files and docs | No | No | |
| Calendar | No | No | |
| Contacts | No | No | |
| App activity | No | No | |
| Web browsing | No | No | |
| App info and performance | No | No | No crash logs or diagnostics leave the device |
| Device or other IDs | No | No | No advertising ID, no device ID |

## Stored on the device only
Best times, unlocked levels, the chosen car and settings are written to local storage on the phone. They stay there, are not readable by us, and disappear when the app is uninstalled or its data is cleared. Play does not treat local-only storage as collection, so the answer above stays "No".

## Security practices
- Data is not transmitted, so there is no in-transit question to answer.
- No data deletion request route is needed because no data is held on a server. The in-app answer for the user is: clear the app data or uninstall.

## Consistency check
The privacy policy at https://mohamedgamalelmahdy.github.io/masr-delivery/privacy-policy.html says the same thing in Arabic. If either document changes, change both in the same commit.
