# Open_

An Android WebView shell for web content and media assets, packaged as a mobile project rather than a hosted site.

## Why It’s Useful

`open_` is the kind of repo you reach for when you already have a web experience or prototype and want to move it into a distributable Android wrapper quickly.

## What It Does

- wraps web content inside an Android app shell
- includes a standalone HTML prototype and image assets
- provides a Gradle-based Android Studio project for building and testing

## Project Structure

```text
open_/
|-- app/
|   `-- src/main/
|       |-- java/
|       `-- res/
|-- photos/
|-- index (2).html
|-- build.gradle.kts
`-- README.md
```

## Requirements

- Android Studio
- Android SDK

## Installation

Open the project in Android Studio and let Gradle sync, or build from the command line:

```bash
gradlew.bat assembleDebug
```

## Run Locally

Install the app on a device or emulator:

```bash
gradlew.bat installDebug
```

## How It Works

- `MainActivity.java` hosts the WebView runtime.
- `index (2).html` represents the web-side prototype or content layer.
- `photos/` contains supporting imagery used by the project.
- the Android project wraps everything into a deployable mobile app.
