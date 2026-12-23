<p align="center">
  <img src="screenshots/banner.png" alt="Scripta — Calm medication schedules, refill runway tracking, and glanceable widgets" width="100%" />
</p>

# Scripta

A calm, local-first medication reminder and adherence tracking app built with SwiftUI and WidgetKit.

## Overview

Scripta organizes daily medications along a clear chronological timeline with meal context, remaining supply counts, and one-tap confirmation — no accounts, no sign-up walls, and no noisy alarms. An App Group store powers Home Screen widgets and on-device PDF reports so schedules stay glanceable and easy to share at appointments.

## Highlights

- **Daily Timeline (`Today`)**: Chronological dose schedule grouped by time with completion ring, meal-relative pills, live stock counts, and one-tap logging.
- **Treatment Vault (`Treatments`)**: Active medication directory with form filters (tablet, capsule, liquid, injection), schedule windows, and quick refill tracking.
- **Adherence History (`Progress`)**: Monthly compliance calendar distinguishing taken, partial, missed, and unscheduled days alongside current and longest streaks.
- **Widgets & Doctor Reports**: Shared App Group widgets (next dose, daily summary, streak, low-stock warnings) plus clean on-device PDF exports.
- **Privacy & Controls (`Settings`)**: Lock-screen name hiding ("Time for your dose"), Face ID app lock, test reminders, and an optional care-partner escalation model.<sub>*</sub>
- **Calm Routine Setup**: Step-by-step onboarding designed around meals and bedtime rather than dense forms.

<sub>* Remote care-partner push alerts require deploying the companion APNs relay Worker; by default the app runs in local-only mode and records escalation steps on device.</sub>

## Interface Showcase

| Daily Timeline | Treatment Vault | Adherence History |
| :---: | :---: | :---: |
| <img src="screenshots/01-today.png" alt="Daily Timeline" width="260" /> | <img src="screenshots/02-treatments.png" alt="Treatment Vault" width="260" /> | <img src="screenshots/03-progress.png" alt="Adherence History" width="260" /> |
| **Widgets & Reports** | **Private by Design** | **Calm Setup** |
| <img src="screenshots/04-widgets.png" alt="Widgets and Reports" width="260" /> | <img src="screenshots/05-privacy.png" alt="Privacy and Settings" width="260" /> | <img src="screenshots/06-onboarding.png" alt="Onboarding Setup" width="260" /> |

<sub>Captured directly from the iOS 26.5 Simulator (iPhone 17 Pro Max, 1320 × 2868) using Scripta's built-in ephemeral screenshot mode.</sub>

## Technical Specifications

- **Platform**: iOS 18.5+
- **Frameworks**: SwiftUI, WidgetKit, UserNotifications, App Intents, LocalAuthentication
- **Data Sharing**: App Group container (`group.comMesh.Scripta`) syncing shared JSON between the main app and widget extension
- **Iconography**: Phosphor Icons (fill and duotone weights) rendered via bundled template vector assets
- **Privacy**: No patient account, local-first storage, and lock-screen medication name hiding

---

The source code for Scripta is private. This repository serves as a portfolio showcase of the application's interface design and technical architecture.
