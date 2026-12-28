# Smart Pantry Manager
A Java Android application that helps users reduce food waste by tracking ingredients they have at home and suggesting recipes based strictly on what's currently in their pantry.

## Technologies Used

- Java                    (Main programming language used for application development)
- Android SDK             (Android application development framework)
- XML                     (Used to design application layouts and user interfaces)
- SQLite                  (Local database storage for pantry ingredients, recipes and user information)
- SQLiteOpenHelper        (Database creation and management)
- AndroidX AppCompat      (Backward-compatible Android UI components)
- AndroidX RecyclerView   (Displaying pantry ingredients and other list-based information)
- AndroidX Fragments      (Fragment-based Android UI support)
- Material Components     (UI components and visual elements)
- Gradle (Kotlin DSL)     (Project build configuration and dependency management)
- Android Studio          (Development environment)

## Features

- Add, edit and delete pantry ingredients (name, quantity, unit, expiry date)
- View all pantry items in a list
- Get recipe suggestions that strictly match your available ingredients
- View full recipe details, including ingredients and preparation steps
- Adjust settings such as expiry alerts and measurement units
- User login and registration

## Database

This app uses SQLite, implemented locally on device via SQLiteOpenHelper. All pantry items, recipes and recipe ingredient requirements are stored in local SQLite tables, with full CRUD support and persistence between app sessions.

## Setup & Run Instructions

- Android Studio
- Android SDK (API 35)
- Android emulator or a physical Android device (Android 7.0 / API 24 or higher)

1. Clone the repository:
    git clone https://github.com/ryanreevesnaidoo/Smart-Pantry-Manager.git
2. Open the project in Android Studio.
4. Select Open and locate the cloned Smart-Pantry-Manager project folder.
5. Allow Android Studio to complete the Gradle Sync process.
6. Connect an Android device or launch an Android emulator.
7. Select the app run configuration.
8. Click the Run button to build and launch the application.
