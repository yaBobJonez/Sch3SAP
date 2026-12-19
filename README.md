# Sch3SAP

_Sch3SAP (School 3 Scheduled Audio Player)_ is a cross-platform JavaFX desktop utility built to automate playing bell audio at scheduled class start and recess times.

> **Note:** The project is complete and archived.
It was written for Kyiv School #3 after a request to automate manual bell ringing; Sch3SAP ended up unused in practice, but remains a working app.
The UI is in **Ukrainian only**.

![Sch3SAP v2.0 Interface](https://yabobjonez.github.io/projects/Sch3SAP/images/2_Interface.png)

## Features

This repository reflects the simplified _v2.0_ design, where the timetable is hardcoded and you only choose the start and end bell audio.
For the earlier _v1.2_ release with a custom queue and import/export settings, see the [project page](https://yabobjonez.github.io/projects/Sch3SAP/).

- **Automated bell schedule:** schedules separate audio tracks for the start and end of the 8 class periods:
  - Class start: 08:30, 09:25, 10:20, 11:20, 12:25, 13:20, 14:10, 15:00
  - Class end (recess): 09:15, 10:10, 11:05, 12:05, 13:10, 14:05, 14:55, 15:45
- **Audio format support:** JavaFX Media supports `.mp3`, `.aiff`, and `.wav` files via `MediaPlayer`.
- **Preset persistence:** automatically reads saved audio file paths from a local `./Preset.s3dn` file on startup if present.
- **Single-instance Windows wrapper:** includes Launch4j configuration (`winWrapperConfig.xml`) to package a Windows executable with a single-instance mutex.

## Tech Stack

- Java 11, JavaFX 15.0.1 (Controls, FXML, Media)
- Maven, `maven-shade-plugin`, `javafx-maven-plugin`, Launch4j (Windows)
- GitHub Actions workflows for Linux, macOS, and Windows builds

## Building Locally

Requires JDK 11+ and Maven. It automatically detects your OS profile and outputs `sch3sap-1.0.3-<platform>.jar`.

1. Clone the repository: `git clone https://github.com/yaBobJonez/Sch3SAP.git`
2. Navigate into the project directory: `cd Sch3SAP`
3. Build and package the JAR: `mvn compile package`
