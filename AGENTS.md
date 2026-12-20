# How to Build Network Firewall Tester on Watch

HarmonyOS smart watch codelab for ArkData local storage. Despite the name, the code stores **employee records**, not firewall test results: an RDB table `EMPLOYEE` (seeded with six rows, two with a NULL name) is listed on an "All" tab, filtered with `RdbPredicates.isNull('NAME')` on a "NULL" tab, and extended from an "Add" form (empty name inserts NULL). A header shows the store `version` and `rebuilt` status. A "Prefs" tab reads and writes key/value pairs through `sendablePreferences`. At startup `EntryAbility` also exercises `preferences`, `sendableRelationalStore.toSendableAsset` and `sendablePreferences.has` (results only in the log). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) with `Tabs` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); `modelVersion` 6.0.1 in `oh-package.json5` |
| Kits | ArkData (`relationalStore`, `sendableRelationalStore`, `preferences`, `sendablePreferences`), ArkTS (`lang.ISendable`), ArkUI (`PromptAction`), Ability Kit, Basic Services Kit |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Sets contexts, initializes preferences and the RDB store, runs startup checks, loads `pages/Index`; closes the store on destroy |
| `entry/src/main/ets/database/DatabaseHelper.ets` | Singleton: `EmployeeDB.db` (`SecurityLevel.S3`), table creation, seed data, queries, insert, `preferences` (`employee_settings`), sendable asset helpers |
| `entry/src/main/ets/database/SendablePreferenceHelper.ets` | Singleton around `sendablePreferences` store `sendable_store` (get, put, has, delete) |
| `entry/src/main/ets/model/Employee.ets` | Row model and `fromResultSet` mapping |
| `entry/src/main/ets/pages/Index.ets` | Version/rebuilt header and the All, NULL, Add, Prefs tabs |

## Data model

- `EMPLOYEE(ID INTEGER PK AUTOINCREMENT, NAME TEXT, AGE INTEGER, SALARY REAL, ASSET_DATA TEXT)`; `ASSET_DATA` is never written.
- Seed rows are inserted only when the table is empty. `rdbStore.version` is set to 2 on every open.
- A NULL name is the point of the sample: keep `name: string | null` through the model, insert and UI.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later (the README names 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
