# RRR Chat - Application Blueprint

## 1. Overview

RRR Chat is a production-ready, feature-rich voice chat application built with Flutter and Firebase. It provides real-time voice communication, social features, and a virtual economy. The architecture is designed to be clean, scalable, and maintainable, following the best practices of modern Flutter development.

## 2. Style, Design, and Features

### Architecture & Tech Stack
- **Framework:** Flutter
- **Backend & Services:** Firebase (Authentication, Firestore, Storage, Cloud Messaging)
- **State Management:** Provider
- **UI:** Material Design 3, Responsive, Dark/Light Theme support
- **Navigation:** `go_router` for declarative routing
- **Folder Structure:** Feature-first, layered architecture (presentation, domain, data, core)

### Core Features (Initial Implementation)
- **Authentication:** Splash, Onboarding, Login (Email/OTP/Google), Registration.
- **Theming:** Centralized theme management for light and dark modes using `google_fonts`.
- **Navigation:** Setup of main navigation routes.
- **Foundation:** Creation of all necessary files and folders with placeholder content.

## 3. Current Development Plan

**Phase 1: Project Setup & Foundation**

The initial phase focuses on establishing the project's structure, installing dependencies, and creating the foundational UI and logic.

**Steps:**

1.  **Create Directory Structure:** Generate all the folders and sub-folders as specified in the prompt to ensure a clean, organized, and scalable architecture from the start.
2.  **Add Dependencies:** Update `pubspec.yaml` with all the necessary packages for Firebase, state management, navigation, and UI enhancements.
3.  **Implement Core `main.dart`:**
    - Initialize Firebase.
    - Set up a `ThemeProvider` to manage light/dark modes.
    - Configure the `MaterialApp` with the application's themes.
4.  **Create Placeholder Screens:** Generate files for every specified screen and widget. Each file will contain a basic `StatelessWidget` with a `Scaffold` and a `Text` widget to indicate its purpose. This allows the entire application skeleton to be visualized and navigated from the beginning.
5.  **Set up Initial Navigation:** Create a basic routing file to navigate between the initial screens (e.g., from Splash to Onboarding).
