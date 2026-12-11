# Expense Tracker

Native Java Android expense ledger using Room `2.6.1` persistence, `MPAndroidChart v3.1.0`, and XML layouts.

**Status:** `PROTOTYPE` (compact Android implementation) · **Licence:** All rights reserved

## Overview
Expense Tracker is an offline Android personal-finance ledger written entirely in **Java** (`8` application classes, `0` Kotlin files) targeting Android SDK `36` (`minSdk 23`, `AGP 8.13.2`). It persists transactions locally via Room `2.6.1` (`AppDatabase.java`) and renders summary breakdowns with `MPAndroidChart v3.1.0` across XML-based views (`MainActivity`, `SummaryActivity`, `AddTransactionDialog`).

## Key Capabilities
- **Local Room persistence:** [`AppDatabase.java`](https://github.com/SAHAL-gpp-hub/expense-tracker/blob/b4d1e50/app/src/main/java/com/example/expensetracker/AppDatabase.java) and [`build.gradle.kts`](https://github.com/SAHAL-gpp-hub/expense-tracker/blob/b4d1e50/app/build.gradle.kts) configure Room `2.6.1` persistence on Android.
- **Charted summaries & dialogs:** [`MainActivity.java`](https://github.com/SAHAL-gpp-hub/expense-tracker/blob/b4d1e50/app/src/main/java/com/example/expensetracker/MainActivity.java), [`SummaryActivity.java`](https://github.com/SAHAL-gpp-hub/expense-tracker/blob/b4d1e50/app/src/main/java/com/example/expensetracker/SummaryActivity.java), and `AddTransactionDialog` integrate `MPAndroidChart v3.1.0` with XML layouts.

## Architecture
```mermaid
flowchart LR
  UI["MainActivity / AddTransactionDialog (Java + XML)"] --> DB["Room 2.6.1 (AppDatabase.java)"]
  DB --> CH["SummaryActivity (MPAndroidChart v3.1.0)"]
```

## Stack
- **Language & Build:** Java (`8` classes, `0` `.kt` files), Gradle Kotlin DSL (`AGP 8.13.2`, `compileSdk 36`, `minSdk 23`)
- **Persistence & UI:** Room `2.6.1`, `MPAndroidChart v3.1.0`, Android XML layouts

## Visuals & Demo
- Device screenshots pending clean Gradle build verification.

## Run It
- **Prerequisites:** Android SDK `36`, JDK `17+`.
- **Build:** `./gradlew assembleDebug` (after reviewing `app/build.gradle.kts` & `gradle/libs.versions.toml`).

## Project Structure
- `app/src/main/java/` — `8` Java application classes (`MainActivity`, `SummaryActivity`, `AddTransactionDialog`, `AppDatabase`, entities/DAOs)
- `app/build.gradle.kts` & `gradle/libs.versions.toml` — Dependencies (`Room 2.6.1`, `MPAndroidChart v3.1.0`)

## Status and Known Limitations
- Contains `0` CI workflows and `2` unmodified Android template tests (`ExampleInstrumentedTest` has an `applicationId` mismatch).
- Uses the default `com.example` package namespace.

## Licence
All rights reserved.

Last verified: 2026-12-11
