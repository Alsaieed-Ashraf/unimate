# UniMate — Smart University Student Companion App

**University:** Alexandria National University (ANU)  
**Team:** Tesseract  
**Platform:** Flutter (Material 3) + Firebase (Auth, Firestore, Storage) + Open Library API

UniMate helps university students manage their academic study tasks and search for reference textbooks and course reading materials in one clean, focused companion app.

## Core Features

1. **Student Authentication & Profile (`firebase_auth` + `cloud_firestore` + `firebase_storage`)**
   - Sign in or create a student account with email, password, full name, university, and major.
   - Student profile stored in Firestore at `users/{uid}` and viewable/editable from the Profile tab.
   - Upload and update a student profile avatar via `image_picker` and `firebase_storage` (`users/{uid}/avatar.jpg`).

2. **Real-Time Study Tasks (`cloud_firestore` `StreamBuilder` + Offline Persistence)**
   - Real-time task list streamed from `users/{uid}/study_tasks` with Firestore offline persistence enabled.
   - Add tasks and assignments through a validated `Form` with `DropdownMenu` selectors for category and priority, plus a due date picker.
   - Toggle task completion with Firestore `update()` and swipe to delete safely via `Dismissible.confirmDismiss` + `delete()`.

3. **Academic Textbook & Resource Search (`http` + Open Library API)**
   - Queries `https://openlibrary.org/search.json?q=...&limit=15` using the `http` package and typed `fromJson` factory constructors.
   - Explicitly handles **Loading**, **Empty**, **Timeout / Offline Error** (with **Retry**), and **Success** UI states.
   - Opens a dedicated **Book Details** screen with cover preview, author(s), publication metadata, subjects, and quick "Add Reading Task" integration.

## Architecture & Project Structure

- **State Management:** `provider` (`ChangeNotifier`, `ChangeNotifierProvider`, `MultiProvider`, `context.watch`, `context.read`)
- **Navigation:** Imperative `Navigator.push`, `Navigator.pop`, and `Navigator.pushReplacement` with `MaterialPageRoute`
- **Security Rules:** Per-user Firestore and Storage security rules defined in `firestore.rules` and `storage.rules`

```text
├── firestore.rules
├── storage.rules
└── lib/
    ├── main.dart
    ├── firebase_options.example.dart
    ├── theme/
    │   └── app_theme.dart
    ├── models/
    │   ├── book_resource.dart
    │   ├── study_task.dart
    │   └── user_profile.dart
    ├── services/
    │   ├── auth_service.dart
    │   ├── book_api_service.dart
    │   ├── firestore_service.dart
    │   └── storage_service.dart
    ├── providers/
    │   ├── auth_provider.dart
    │   └── book_search_provider.dart
    ├── screens/
    │   ├── add_study_task_screen.dart
    │   ├── auth_screen.dart
    │   ├── book_details_screen.dart
    │   └── home_screen.dart
    └── widgets/
        ├── book_cover_image.dart
        ├── profile_tab.dart
        ├── state_message_view.dart
        ├── study_tasks_tab.dart
        └── textbooks_tab.dart
```

## Setup

1. Install dependencies:
   ```bash
   flutter pub get
   ```
2. Configure Firebase for your project:
   - Run `flutterfire configure` (or copy `lib/firebase_options.example.dart` to `lib/firebase_options.dart` and place `google-services.json` in `android/app/`).
   - Enable **Email/Password** authentication, **Cloud Firestore**, and **Firebase Storage** in the Firebase Console.
   - Deploy `firestore.rules` and `storage.rules` to your Firebase project.
3. Run the app:
   ```bash
   flutter run
   ```
4. Run static analysis and tests:
   ```bash
   flutter analyze
   flutter test
   ```
