# Shia Clock (Android)

A native Android companion to the live web app **[Shia Clock](https://shia-clock.web.app/)**, bringing celestial-styled Shia prayer times, a live clock dial, lunar and weather views, and a home-screen widget to mobile.

Built with **ELPL** (compiling to JVM bytecode) and **Material Design 3**.

## Features

- **Dynamic Sky & Celestial Dial** — Full-bleed animated `SkyView` paired with a custom `ClockDialView` set against a night-gold palette (`#090D1A`, `#10162E`, `#E8BE63`, `#FFF4D6`).
- **Live Hero Clock & Countdown** — Tabular-numeral live clock (`HH:MM:SS`), upcoming prayer chip, countdown timer, and an interval progress bar (`LinearProgressIndicator`).
- **Daily Prayer Schedule** — Dedicated Material 3 cards for **Fajr**, **Sunrise**, **Zuhr**, **Asr**, **Maghrib**, and **Isha**, plus extra times and midnight labels.
- **Today, Moon & Weather** — Dedicated sections for the current date (including Hijri date display), a custom `MoonView`, and a `WeatherView`.
- **Home-Screen Widget** — `ShiaClockWidget` displays the saved location, upcoming prayer time, and quick Fajr / Zuhr / Maghrib summary with tap-to-open and manual refresh support.
- **Location Picker & Options** — Switch/set coordinates and manage preferences via `LocationPickerActivity` and `ClockOptionsSheet`.

## Project Structure

- `MainActivity.elpl` — Main screen wiring the live clock, prayer cards, date/moon/weather sections, and widget refreshes.
- `PrayerTimeEngine.elpl` — Prayer time calculations and day-start timestamps.
- `ShiaClockWidget.elpl` — `AppWidgetProvider` implementation for the home-screen widget.
- `WidgetFlags.java` — Tiny Java helper combining `PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE` (workaround for ELPL JVM compiler boolean-only `or`).
- `LocationPickerActivity.elpl` & `ClockOptionsSheet.elpl` — Location selection and app settings sheet.
- `ClockBannerAdController.elpl` — Optional banner ad container handling.
- **Custom Views:** `SkyView`, `ClockDialView`, `MoonView`, `WeatherView`.
- **Key Layouts & Resources:**
    - `res/layout/activity_main.xml` (styled Material 3 layout)
    - `res/layout/widget_shia_clock.xml` (home-screen widget layout)
    - `res/xml/shia_clock_widget_info.xml` (widget provider metadata)

## Build & Run

1. Open the project in **Android Studio** with your local ELPL compiler plugin/JAR configured.
2. Verify `res/layout/widget_shia_clock.xml` and `res/xml/shia_clock_widget_info.xml` are present and registered in `AndroidManifest.xml`.
3. Build and install:
   ```bash
   ./gradlew :app:assembleDebug
