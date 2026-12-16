# DevAcademy Pro (courses_app)

Flutter courses app (Arabic, right-to-left) with a Gemini chatbot (Firebase AI Logic).

## Run
1. flutter pub get
2. flutter run   (Android phone or emulator)

## Screens (bottom bar, right to left)
Home - All courses - Chat bot - My courses - Account (profile, settings, dark mode).
The bell at the top opens the notifications page.

## One-time Firebase console steps
1. Build > AI Logic > Get started > Gemini Developer API.
2. Run the app, open the chat tab, send a message. The terminal prints
   "Enter this debug secret into the allow list ..." with a long code.
   Copy it into Firebase console > App Check > Apps > your Android app >
   Manage debug tokens. Then send a message again.

## Notes
- Project: courses-app-99dcb, Android package com.example.courses_app.
- Chat model name: kGeminiModel in lib/screens/chat_screen.dart.
- NDK 28.2.13676358 and CMake 3.22.1 must be installed in your Android SDK.
- "My courses", notifications and the course list are sample data for now
  (lib/models/course_meta.dart, lib/screens/notifications_screen.dart).
  They are meant to move to the database (Firestore) later.
- Course videos: each course page already has a place for the intro video.
