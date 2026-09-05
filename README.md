# Scripta 💊

A modern, tactile medication management application built with **SwiftUI** and **WidgetKit**. Designed according to Apple Human Interface Guidelines with tactile physics and continuous squircles, Scripta ensures you never miss a dose, lose track of refills, or fall behind on your treatment schedule.

## ✨ Key Features

* **Tactile Design System:** Custom iOS 18+ interface featuring continuous squircle geometry, spring physics, and haptic feedback.
* **Interactive Capability Tour:** Guided onboarding introducing medication scheduling, intake reminders, and low-stock alerts.
* **Today Schedule & Quick Actions:** Chronological dose timeline with one-tap completion and interactive progress rings.
* **Smart Stock & Refill Alerts:** Automatic pill inventory tracking with proactive low-stock warnings.
* **Adherence Analytics:** Visual calendar and streak tracking to monitor medication compliance over time.
* **WidgetKit Integration:** Small (dose countdown), Medium (daily schedule timeline), and Large (weekly adherence + refill alerts) Home Screen widgets.

## 📸 Preview

| Today Schedule | Treatment Vault | Progress & Adherence | Capability Tour |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/today.png" width="200"> | <img src="screenshots/treatments.png" width="200"> | <img src="screenshots/progress.png" width="200"> | <img src="screenshots/widgets.png" width="200"> |

## 🛠 Technical Details
* **Frontend:** 100% SwiftUI (iOS 18+ tactile design tokens)
* **Extensions:** WidgetKit Extension (Small, Medium, Large)
* **Architecture:** MVVM, App Groups container for widget data sharing
* **Interactions:** Custom spring animations, UIImpactFeedbackGenerator, SF Symbols 5 hierarchical rendering

---

> [!NOTE]
> **Portfolio Showcase:** The source code for Scripta is hosted in a private repository. This public mirror serves to demonstrate the app's architectural design, UI/UX implementation, and feature set.
