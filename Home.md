# Helios Habit Continuum

> **Cross-device behavioral analytics and telemetry** connecting mobile and desktop environments into a unified workflow.

---

## At a Glance

| Area | Details |
| --- | --- |
| **Repository** | `tpappy83/helios-habit-continuum` (`main` branch) |
| **Core Surfaces** | Mobile `app` (Kotlin / Android), `windows-companion`, and Python tooling |
| **Build & Config** | Gradle (`build.gradle.kts`, `gradle.properties`, `settings.gradle.kts`) & `.env.example` |
| **Usage Terms** | Non-commercial, no unauthorized reproduction — see `LICENSE` and `CONTRIBUTING.md` |

---

## Project Architecture

`helios-habit-continuum` is organized around bridging mobile and desktop activity through a Material Design 3 interface and telemetry pipeline:

- **`app/`** — Android client and UI layer built with Kotlin and Gradle.
- **`windows-companion/`** — Desktop companion component supporting cross-device continuity with Windows.
- **Python & Automation** — Supporting scripts and workflows alongside Gradle build files and `.github` configuration.
- **`assets/` & `metadata.json`** — Project assets and application metadata.

---

## Local Setup & Quick Start

1. **Clone the repository** and open the project in Android Studio or your preferred editor.
2. **Configure environment variables:** Copy `.env.example` to a local `.env` file (keep real secrets local and out of version control).
3. **Build & run:** Use Gradle (`./gradlew` on Unix/macOS or `gradlew.bat` on Windows) to build and run the target components.

---

## Contributing, Security & Governance

- **Contributions:** Review `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` before opening an issue or pull request. All submissions are subject to the repository's non-commercial and no-reproduction terms.
- **Security:** Never commit secrets, API keys, or credentials. Report vulnerabilities privately rather than in public issues, and review `SECURITY.md` and repository security alerts before making changes.

---

## Wiki Navigation

- **Home** — Project overview, architecture map, and setup entry point.
- *Add additional wiki pages* (such as `Architecture`, `Android-and-Companion-Setup`, or `Telemetry-Notes`) from the wiki sidebar as documentation grows.