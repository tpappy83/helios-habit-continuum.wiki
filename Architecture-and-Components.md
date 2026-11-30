# Architecture & Components

`helios-habit-continuum` is designed as a cross-device behavioral analytics and telemetry platform connecting mobile and desktop environments into a unified system.

---

## High-Level System Overview

```text
+-----------------------------------+        +-----------------------------------+
|      Mobile Client (`app/`)       |        |    Desktop Companion              |
|  Kotlin / Material Design 3       | <----> |  (`windows-companion/`)           |
|  Android & Gradle Build           |        |  Windows Desktop Continuity       |
+-----------------+-----------------+        +-----------------+-----------------+
                  |                                            |
                  +----------------------+---------------------+
                                         |
                                         v
         +---------------------------------------------------------------+
         |        Shared Repository & Tooling Layer                      |
         |  Gradle (`build.gradle.kts`, `settings.gradle.kts`), Python,   |
         |  `.github` Workflows/Security, `assets/`, `metadata.json`     |
         +---------------------------------------------------------------+