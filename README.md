# alarm_app

A simple Flutter alarm application that lets users schedule a local notification at a chosen date and time, with an optional custom message.

## Features

- **Schedule an alarm** for any future date and time using a built-in date/time picker.
- **Custom alarm message** — type a message that will appear as the notification title (falls back to a default message if left empty).
- **Local notifications** delivered at the scheduled time via `flutter_local_notifications`, so the alarm fires even without a backend or network connection.
- **Timezone-aware scheduling** using the `timezone` package, so the alarm fires at the user's local time.
- **Confirmation feedback** — a `SnackBar` confirms the scheduled time after the alarm is set.
- **Android-ready** with `androidAllowWhileIdle` enabled so the notification fires while the device is idle.

## State Management

This project uses Flutter's built-in state management — no external state management library (Provider, Bloc, Riverpod, GetX, etc.) is used.

- **`StatefulWidget` + `setState`** — `AlarmScreen` (`lib/Screens/set_alarms.dart`) is a `StatefulWidget` whose `_AlarmScreenState` holds the selected `alarmTime` and rebuilds via `setState` whenever the user picks a new date/time.
- **`TextEditingController`** — manages the alarm message text input and is initialized in `initState`.
- **Singleton service** — `NotificationService` (`lib/services/notification_services.dart`) is implemented as a singleton via a factory constructor, providing a single shared instance for initialization and scheduling notifications across the app.
- **`MaterialApp` + `StatelessWidget` root** — `MyApp` in `lib/main.dart` is stateless; the notification service is initialized once in `main()` before `runApp`.

## Project Structure

```
lib/
├── main.dart                          # App entry point; initializes NotificationService
├── Screens/
│   └── set_alarms.dart                # Alarm screen UI (date/time picker + message + Set button)
└── services/
    └── notification_services.dart     # Singleton wrapping flutter_local_notifications
```

## Dependencies

- [`flutter_local_notifications`](https://pub.dev/packages/flutter_local_notifications) — schedules and displays local notifications.
- [`flutter_datetime_picker`](https://pub.dev/packages/flutter_datetime_picker) — date/time picker widget.
- [`date_time_picker`](https://pub.dev/packages/date_time_picker) — inline date/time field used on the alarm screen.
- [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) — iOS-style icons.
- `timezone` — timezone-aware scheduling for notifications.

## Getting Started

1. Make sure you have Flutter installed (this project targets Dart SDK `>=2.12.0 <3.0.0`).
2. Install dependencies:
   ```bash
   flutter pub get
   ```
3. Run the app on a connected device or emulator:
   ```bash
   flutter run
   ```

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://flutter.dev/docs/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://flutter.dev/docs/cookbook)

For help getting started with Flutter, view the
[online documentation](https://flutter.dev/docs), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
