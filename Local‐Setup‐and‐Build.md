# Local Setup & Build Guide

This guide walks through setting up `helios-habit-continuum` locally for development across the Android client (`app/`), desktop companion (`windows-companion/`), and supporting scripts.

---

## 1. Prerequisites & Required Tools

Install the following before cloning or syncing the project:

| Tool | Purpose | Notes |
| --- | --- | --- |
| **Git** | Source control & branching | Create feature branches rather than committing directly to `main` |
| **JDK (17 or compatible)** | Gradle & Kotlin compilation | Required for `./gradlew` / `gradlew.bat` builds |
| **Android Studio & Android SDK** | Building and running `app/` | Includes Android SDK Manager, emulator/device tools, and Gradle sync |
| **Python 3.x** | Supporting scripts & analytics utilities | Used for Python tooling (`12.5%` of repository footprint) |
| **Windows 10/11 Environment** | Building/running `windows-companion/` | Required if working on Windows desktop continuity features |

---

## 2. Clone & Configure Environment Variables (`.env`)

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/tpappy83/helios-habit-continuum.git](https://github.com/tpappy83/helios-habit-continuum.git)
   cd helios-habit-continuum