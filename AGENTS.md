# How to Implement Adaptive Haptics with Fallback on HarmonyOS Wearables

HarmonyOS smart watch sample ("HapticLab") that gives haptic feedback adapted to the device. At start it asks `vibrator.isSupportEffect` for seven presets and shows a support table; TAP, SUCCESS, WARNING and ERROR buttons play the first supported preset or a time-based fallback (Force fallback switch to test it); Heartbeat, Notification, Countdown and SOS patterns play from a small JSON step list with chained `setTimeout` calls, with a step strip that highlights the current step. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible 6.0.1(21), target 6.1.1(24) (`build-profile.json5`) |
| Kits | Sensor Service Kit (`vibrator`: `isSupportEffect`, `startVibration`, `stopVibration`), Basic Services Kit (`BusinessError`) |
| Permissions | `ohos.permission.VIBRATE` |
| Tests | 12 local unit tests with `@ohos/hypium` and a fake clock in `entry/src/test/Haptics.test.ets` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Support table, feedback and pattern buttons, step strip, error banner, event log; stops everything in `onPageHide`/`aboutToDisappear` |
| `entry/src/main/ets/haptics/PresetCatalog.ets` | Queries each preset once; an error counts as unsupported |
| `entry/src/main/ets/haptics/HapticPlayer.ets` | Semantic feedback to preset list or time-based fallback |
| `entry/src/main/ets/haptics/PatternSequencer.ets` | Plays steps through injectable `Scheduler` and `VibratorDriver` (`TIMER_SCHEDULER` in the app, fake in tests) |
| `entry/src/main/ets/haptics/PatternStep.ets`, `Patterns.ets` | `{"vib":ms}` / `{"gap":ms}` steps and the four patterns |
| `entry/src/main/ets/haptics/SystemVibrator.ets` | Real `vibrator` driver |

## Playback invariants

- Each step first stops the vibrator; a new pattern or a preset feedback clears the old timer and stops the vibrator, so nothing overlaps.
- Keep the sequencer free of direct `setTimeout`/`vibrator` calls; tests depend on the injected scheduler and driver.
- Supported presets differ per device; the emulator can report none.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later with the API 21+ SDK; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (the emulator does not vibrate). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Unit tests: `hvigorw --mode module -p module=entry@default -p product=default -p buildMode=test test`.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
