# How to use notification with WantAgent?

HarmonyOS smart watch codelab for Notification Kit. The page has two buttons: **Simple Notification** publishes a basic text notification (id 1, "SmartWord" reminder), and **Notification with Agent** builds a `WantAgent` (`START_ABILITY`) and publishes a basic text notification (id 6) whose tap and single **OK** action button both carry that agent. A toast confirms each successful publish. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Notification Kit (`notificationManager`), Ability Kit (`wantAgent`), Basic Services Kit, Performance Analysis Kit |
| Permissions | None declared |
| Bundle name | `com.hmosdemos.wearable.how_to_use_notifications` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Title and the two buttons |
| `entry/src/main/ets/service/NotificationService.ets` | `triggerSimpleNotification`, `triggerNotificationWithAgent` (WantAgent + action button) |
| `entry/src/main/module.json5` | Module config; the home skill uses the `action.system.home` action |

## Before it runs

- The `WantAgent` target in `NotificationService.ets` uses `bundleName: 'com.example.notificationwithwantagent'`, which is not this app's bundle name (`AppScope/app.json5`). Point it at the real bundle for the tap to open the app.
- Notifications must be enabled for the app on the watch. The code does not call `notificationManager.requestEnableNotification`, so if the app's notification switch is off, `publish` returns an error until it is turned on in settings or that call is added.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Use distinct notification ids per notification type; publishing with an existing id replaces it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
