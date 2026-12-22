# ParkedHereLite

Parking finder for SportWatch. "Park Here" saves the current GPS position; the single page then shows the elapsed time, the distance to the car and a Canvas compass ring with an arrow for its bearing. The watch vibrates when the distance drops below 10 meters, and the session survives an app restart. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

> **Known issue:** the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator but not reliably on physical SportWatch devices. The same note is in `README.md`; keep it there.

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` 5.0.0(12), `targetSdkVersion` 5.1.0(18) |
| System modules | `@system.geolocation`, `@system.storage`, `@system.vibrator` |
| Permissions | None declared in `config.json`, although the code uses location and vibration |
| Supported devices | GT 4/5/6, GT 4/5 Pro, Fit 3/4, D2, Ultimate (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | The only page: session state, tracking, canvas drawing |
| `common/calculate_distance.js` | Haversine distance in meters and distance text |
| `common/calculate_bearing.js` | Bearing in degrees, 0 to 360, 0 is north |
| `common/format_time.js` | Seconds to `HH:MM:SS` |

## How tracking works

- Storage keys: `loc_park` as `Park|<lat>|<lng>` and `park_start` as Unix seconds. Both must exist for a session to resume; `clearSession` deletes both.
- The timer text is refreshed every 250 ms from `park_start`. `updateLocation()` asks for a position, then `scheduleNextUpdate()` sets the next request 800 ms later, also after a failure.
- The arrow is redrawn only when the bearing changes by more than 5 degrees.
- The arrow is relative to true north, with fixed N/E/S/W labels. No compass sensor is read, so it does not turn with the wrist.
- The canvas exists only while `hasSession` is true, so `getContext` runs in a 200 ms timeout after the flag changes.
- Coordinates in `drawNavigationArrow` and sizes in `index.css` are fixed for a 454 x 454 round screen.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). Real GPS movement needs a physical SportWatch.

## Conventions

- Clear `timerInterval` and `locationInterval` through `clearIntervals()` whenever a session ends or the page is destroyed.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
