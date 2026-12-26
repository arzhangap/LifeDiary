# LifeDiary

A multi-module Android diary application built with Kotlin and Jetpack Compose, designed around feature separation, cloud synchronization, and offline-aware data handling.

LifeDiary allows users to create, organize, and manage personal diary entries with photos, timestamps, and mood indicators. Users can authenticate with Google, synchronize their entries through MongoDB Realm, and store associated images using Firebase Storage.

## Features

- **Authentication:** Sign in with Google using MongoDB Realm authentication.
- **Diary Management:** Create, edit, and delete personal diary entries.
- **Cloud Synchronization:** Synchronize diary data across devices using MongoDB Realm.
- **Image Attachments:** Upload, retrieve, and manage images through Firebase Storage.
- **Mood Tracking:** Associate moods with individual diary entries.
- **Date Filtering:** Browse entries and filter them by date.
- **Offline-Aware Operations:** Track unsuccessful image uploads and deletions locally for later processing.
- **Reactive UI:** Observe application and data states using Kotlin Coroutines and Flow.
- **Modular Architecture:** Separate application features and shared infrastructure into independent Gradle modules.

## Screenshots

The application follows Material Design 3 guidelines and uses Jetpack Compose for its user interface.

<p align="center">
  <img width="200" height="400" src="https://github.com/arzhangap/LifeDiary/assets/17007550/30204ded-979b-434a-a74e-7c8538e55f84" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img width="200" height="400" src="https://github.com/arzhangap/LifeDiary/assets/17007550/0a513c83-e185-4b4e-888b-a6aaeba80f2f" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img width="200" height="400" src="https://github.com/arzhangap/LifeDiary/assets/17007550/f7293475-05df-4a15-94fc-0e94490556d1" />
</p>

## Architecture

LifeDiary uses a multi-module architecture that separates application features from shared infrastructure and data management.

The application is organized around three main areas:

- **App module:** Application entry point, dependency configuration, and navigation orchestration.
- **Feature modules:** Independently organized authentication, diary browsing, and diary editing functionality.
- **Core and data modules:** Shared UI components, utilities, database access, and persistence.

### Module Structure

```text
LifeDiary/
│
├── app/
│   └── Application entry point
│       ├── Navigation graph
│       └── Dependency injection
│
├── core/
│   ├── ui/
│   │   └── Shared Compose components and theme
│   │
│   └── util/
│       └── Shared models, utilities, and connectivity
│
├── data/
│   └── mongo/
│       ├── MongoDB Realm repository
│       └── Room database for image operations
│
└── feature/
    ├── auth/
    │   └── Authentication
    │
    ├── home/
    │   └── Diary browsing and filtering
    │
    └── write/
        └── Diary creation and editing
```

### Architectural Responsibilities

**Feature Modules**

Each feature owns its primary UI and ViewModel logic:

- `auth`: Google sign-in and authentication state.
- `home`: Diary observation, date filtering, and deletion operations.
- `write`: Diary creation, editing, image selection, and deletion.

**Data Module**

The `data:mongo` module encapsulates persistence operations:

- MongoDB Realm handles synchronized diary records.
- Room stores pending image upload and deletion operations.
- Repository interfaces define the diary data operations exposed to the application.

**Core Modules**

- `core:ui` provides reusable Compose components and shared UI styling.
- `core:util` contains shared models, application utilities, connectivity observation, and common state definitions.

### Data Flow

The application separates UI state management from persistence operations.

```text
Compose UI
    │
    ▼
ViewModel
    │
    ▼
Repository / Data Layer
    │
    ├── MongoDB Realm
    │     └── Diary records
    │
    ├── Firebase Storage
    │     └── Diary images
    │
    └── Room
          └── Pending image operations
```

ViewModels expose application state to Compose screens, while Coroutines and Flow handle asynchronous operations and reactive data updates.

## Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Jetpack Compose | Declarative UI |
| Material 3 | UI components and design system |
| Android Navigation Compose | Navigation between features |
| MVVM | Presentation architecture |
| Kotlin Coroutines | Asynchronous operations |
| Kotlin Flow | Reactive data streams |
| Dagger Hilt | Dependency injection |
| MongoDB Realm | Cloud database and synchronization |
| Firebase Authentication | Authentication integration |
| Firebase Storage | Image storage |
| Room | Local persistence |
| KSP | Annotation processing |
| Coil | Image loading |
| Gradle Version Catalog | Centralized dependency management |

## Getting Started

### Prerequisites

- Android Studio
- JDK 17
- Android SDK
- A configured MongoDB Atlas App Services application
- A Firebase project with Authentication and Storage enabled

### Configuration

Before running the application, configure the external services:

1. Configure Google authentication in Firebase.
2. Enable the required Google sign-in integration in MongoDB Realm.
3. Configure the MongoDB application ID in the project's `APP_ID` constant.
4. Configure Firebase Storage and add your project's `google-services.json` file to the `app/` directory.

The application depends on these external services for authentication, cloud synchronization, and image storage.

### Clone the Repository

```bash
git clone https://github.com/arzhangap/LifeDiary.git
cd LifeDiary
```

### Build the Application

On Linux or macOS:

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

### Run Tests

```bash
./gradlew test
```

For instrumented Android tests:

```bash
./gradlew connectedAndroidTest
```

## Project Background

LifeDiary started as an exploration of Android application development and Clean Architecture principles. It was subsequently restructured into a multi-module project to improve feature separation, isolate shared responsibilities, and make the codebase easier to maintain and extend.

The project is a variant of [Stevdza-San's DiaryApp](https://github.com/stevdza-san/DiaryApp), with its modular architecture based on the original project's modular branch.

## License

This project retains the MIT license and attribution from its original source. See the [original project](https://github.com/stevdza-san/DiaryApp) for the upstream license and attribution.
