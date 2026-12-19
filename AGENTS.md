# How To Add Rotating Verifier Action Before Opening an App

HarmonyOS smart watch codelab that puts a rotation check in front of the app content: the user drags around a circle to rotate an icon from -90° to +90° (±5°), a toast says "Verification successful!" and the page swaps to a placeholder main screen. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | ArkUI (`promptAction`), `@ohos.display` for the screen size |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: `angleBetween` helper, `VerificationDial` (touch handling, threshold check), `MainApp` placeholder, `Index` switching on `isVerified` |
| `entry/src/main/resources/base/media/dislikeIcon.jpg` | The icon that rotates |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Default ability, loads `pages/Index` |
| `screenshots/` | README preview images |

## How the dial works

- `aboutToAppear` reads the default display with `display.getDefaultDisplaySync()` and uses the screen center (in vp) as the rotation pivot, not the dial's own center.
- On `TouchType.Down` the start angle and touch point are stored; on `Move` the signed angle between start and current point (normalized to (-180, 180]) is added to the start angle.
- Verification fires once when `rotateAngle` is in (85, 95); after that touches are ignored and `onVerified` sets `isVerified` in `Index`.
- Put real app content in `MainApp`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
