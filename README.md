# Flight Card

A minimal Android app (Kotlin) that renders three Backpack-styled cards —
flight info, departure, and arrival — using Skyscanner's Backpack design
system.

**Stack:** Kotlin, Android Gradle Plugin, `net.skyscanner.backpack:backpack-android:43.0.0`.

## How to use this

This is a **reference project**, not a substitute for going through the
tutorial yourself in Android Studio. The real value of the task is in the
IDE workflow (project creation, emulator, Gradle sync, Design-view editing).
Two ways to use these files:

1. **Follow the tutorial fresh in Android Studio**, and use the files here
   (especially `activity_main.xml` and `app/build.gradle`) to check your
   work or get unstuck if a step isn't rendering right.
2. **Merge these files into a new "Empty Activity" project** you create
   yourself: create the project as instructed (Kotlin, min SDK 33), then
   replace the generated `app/build.gradle`, `MainActivity.kt`,
   `activity_main.xml`, and `themes.xml` with the versions here, keeping
   Android Studio's auto-generated `AndroidManifest.xml` application ID,
   launcher icons (`mipmap/`), and package name intact (this reference uses
   the placeholder package `com.example.flightcard` — Android Studio will
   generate your own).

## What each file does

- `app/build.gradle` — adds the Backpack dependency exactly as the task specifies
  (`implementation 'net.skyscanner.backpack:backpack-android:43.0.0'`).
- `app/src/main/res/values/themes.xml` — your app theme **must** extend
  `BpkTheme` (`parent="BpkTheme"`) or Backpack components render with no
  styling/tokens applied. This is easy to miss and is the #1 cause of
  "Backpack components look broken" bugs.
- `app/src/main/res/layout/activity_main.xml` — three `BpkCardView`s
  (`net.skyscanner.backpack.card.BpkCardView`), each with
  `app:cornerStyle="large"` and a vertical `LinearLayout` of `BpkText`
  labels inside, matching the tutorial's card → LinearLayout → BpkText
  structure. The heading in each card uses
  `style="@style/bpkTextHeading1"` per the task instructions.
- `app/src/main/java/.../MainActivity.kt` — just inflates the layout.

## A version note

Backpack Android has moved on since v43 — current releases (70+) favor
`app:textStyle="heading4"` as an XML attribute on `BpkText` over the
`style="@style/bpkTextHeading1"` approach, and Maven Central only hosts
recent versions going back so far. If Gradle can't resolve
`backpack-android:43.0.0`, check the [Maven Central listing](https://search.maven.org/artifact/net.skyscanner.backpack/backpack-android)
for the closest available version and swap `style="@style/bpkTextHeadingN"`
for `app:textStyle="headingN"` if the old style resource doesn't exist in
that version.

## What I'd extend first

1. **A real data model.** Right now the flight number, airport codes, and
   times are hardcoded strings in the XML. Add a small `Flight` data class
   (`flightNumber`, `departureCode`, `departureTime`, `arrivalCode`,
   `arrivalTime`) and set the `BpkText` values from `MainActivity.onCreate()`
   via `findViewById`, so the UI reflects real data.
2. **Content descriptions for accessibility.** Backpack cards and text are
   screen-reader friendly by default, but make sure each card has a
   meaningful `android:contentDescription` summarizing it (e.g. "Departure:
   LHR at 14:35") so TalkBack users get the full picture in one swipe rather
   than component-by-component.
3. **A duration/route visual between the two cards.** A simple icon or line
   connecting departure → arrival (Backpack ships flight-landing/take-off
   icons) would make the two cards read as one journey rather than two
   unrelated cards.
4. **Dark mode.** `BpkTheme` supports Backpack's dark palette out of the box
   — try toggling the emulator's system theme and see what, if anything,
   needs adjusting.
5. **Preview/tests.** Add a `@Preview`-equivalent or at minimum an
   Espresso test asserting the flight number, airport codes, and times
   render as expected — useful once the values come from real data instead
   of hardcoded XML.
