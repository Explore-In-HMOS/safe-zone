# Safe Zone

HarmonyOS smart watch app that estimates the distance to another watch from Bluetooth Low Energy signal strength. Each watch advertises and scans at the same time; one page shows the distance in meters on a colored dial with the state DANGER, WARNING or SAFE ZONE. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); `modelVersion` 5.1.0 |
| Kits | Connectivity Kit (`ble`), Ability Kit (`abilityAccessCtrl`), ArkUI, Basic Services Kit |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH` (requested at runtime) |
| OHPM packages | `@ohos/lottie` ^2.0.22 in the root `oh-package.json5`, not imported anywhere |
| Bundle | `com.hmosdemos.wearable.safe_zone` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Dial UI, `DANGER_THRESHOLD` and `WARNING_THRESHOLD`, starts scan and advertising in `aboutToAppear`, stops both in `aboutToDisappear` |
| `entry/src/main/ets/utils/BleAdvertisingManager.ets` | Advertising data, start, enable, disable, stop |
| `entry/src/main/ets/utils/BleScanManager.ets` | Scan filter, RSSI to distance, advertising payload parser |
| `entry/src/main/ets/utils/RequestPermission.ets` | Runtime permission request helper |

## Before it runs

- Two watches with the app open and Bluetooth on; one device alone finds nothing.

## How the distance is measured

- The scan filter accepts only manufacturer ID 4567 with data `[1, 2, 3, 4]`, the same values `BleAdvertisingManager` sends. Change both files together.
- Distance is `10 ^ ((txPower - rssi) / (10 * n))` with `txPower` -59 and `n` 2.0, clamped to 0.1 to 10 m. It is a rough estimate; tune both values with real measurements.
- DANGER is up to 1 m, WARNING up to 3 m, SAFE ZONE above that.
- No BLE connection is made: the "Connected to" text only means that an advertisement was received.
- Only the first result of each scan report is used, and there is no timeout: when the other watch goes out of range, the last distance stays on screen.
- Pass the same `onReceiveEvent` reference to `on` and `off`; it is an arrow function property for that reason.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on two watches. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Stop scanning and advertising when the page goes away; both use the radio continuously.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
