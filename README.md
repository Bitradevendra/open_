# open_

`open_` is an Android Studio project that wraps web content inside a WebView-based mobile application.

## Overview

The repository contains the Android project, a standalone HTML prototype, and image assets used by the app.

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

## Running The Project

Install and run the `app` module on a device or emulator:

```bash
gradlew.bat installDebug
```

## How It Works

- `MainActivity.java` hosts the WebView-based app shell
- `index (2).html` acts as a standalone prototype or content source
- `photos/` contains local image assets used by the project
