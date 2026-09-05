# Scripta

A medication scheduling and adherence tracking app built with SwiftUI and WidgetKit, implementing Apple HIG tactile design principles.

## Overview

Scripta provides schedule management, dose tracking, and low-inventory alerts. The interface is built around custom design tokens featuring continuous squircles, spring physics, and haptic feedback. Home Screen widgets provide immediate visibility into upcoming doses and weekly compliance.

## Core Features

- Intake timeline: Chronological daily schedule with one-tap confirmation and adherence progress rings.
- Inventory management: Automated pill count decrements per taken dose with configurable low-stock threshold warnings.
- Adherence history: Monthly calendar view with streak tracking and compliance rates.
- WidgetKit extension: Small (next dose countdown), Medium (daily timeline), and Large (weekly adherence and stock warnings) widgets sharing data through App Groups.
- Interactive onboarding: Multi-step capability tour for configuring schedules and notification permissions.

## Interface Preview

| Today Schedule | Treatment Vault | Progress & Adherence | Capability Tour |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/today.png" width="200"> | <img src="screenshots/treatments.png" width="200"> | <img src="screenshots/progress.png" width="200"> | <img src="screenshots/widgets.png" width="200"> |

## Technical Specifications

- Platform: iOS 18+
- Frameworks: SwiftUI, WidgetKit, UserNotifications
- Architecture: MVVM with shared storage provider
- Data sharing: App Group container (`group.comMesh.Scripta`) synchronization between main app and widget extension
- UI components: Custom continuous squircle modifiers, tactile spring button styles, and SF Symbols 5 hierarchical rendering

---

The source code for Scripta is private. This repository serves as a portfolio showcase of the application's interface design and technical architecture.
