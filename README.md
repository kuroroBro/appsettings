# appsettings

Public remote switches for apps, served by GitHub Pages (Settings → Pages → Deploy from branch `main`, root).

## tennisvibe/appsetting.json

| Key | Default | Meaning |
|-----|---------|---------|
| `paywallEnabled` | `true` | `false` turns the paywall off: all Pro features are open to everyone. |

URL: https://kurorobro.github.io/appsettings/tennisvibe/appsetting.json

The app reads it at launch and when it becomes active, and keeps the last value if it can't be fetched.
Pages can take ~10 minutes to refresh after a push. Anyone can read these files; they are not a security control.

## vibecap/appsetting.json

| Key | Default | Meaning |
|-----|---------|---------|
| `paywallEnabled` | `true` | `false` turns the paywall off: all VibeCap Pro features are open to everyone and the Settings Pro section is hidden. |

URL: https://kurorobro.github.io/appsettings/vibecap/appsetting.json

Same behavior as TennisVibe. Keep it `true` while the app is in App Review, so the reviewer can see the subscription.

## gonscreen/appsetting.json

| Key | Default | Meaning |
|-----|---------|---------|
| `macModeEnabled` | `true` | `false` hides Mac mode (its tab, desktop window and settings). |
| `macModeEnabledFromVersion` | none | The first app version to show Mac mode, such as `"1.1"`. |
| `macModeEnabledToVersion` | none | The last app version to show it, its updates included: `"1.1"` covers 1.1.4, not 1.2. |

When either version key is given, they decide and `macModeEnabled` is not read.

URL: https://kurorobro.github.io/appsettings/gonscreen/appsetting.json

Every GonScreen build reads this. Mac mode shows unless the file says otherwise.

To show it from 1.1 on, and not in 1.0:

```json
{ "macModeEnabled": false, "macModeEnabledFromVersion": "1.1" }
```

To show it in 1.1 only, not 1.0, 1.2 or 1.3:

```json
{ "macModeEnabled": false, "macModeEnabledFromVersion": "1.1", "macModeEnabledToVersion": "1.1" }
```

A version is the one the App Store shows, not the build number, and must be in quotes; if
either cannot be read, both are ignored. GonScreen 1.0 builds up to 1.1003 do not know
these keys and follow `macModeEnabled`.

Whatever a version shows in App Review, it must keep showing: switching on after review
something that was hidden during it breaks App Store guideline 2.3.1. Same behavior as
the others otherwise.
