# MediQ Frontend V7 — Live Backend Connected

Backend: https://mediq-backend-mmxh.onrender.com/api/v1
Demo login: patient@mediq.demo / Patient12345 (login screen-e prefilled)

## Copy + APK rebuild (Command Prompt, ekta ekta kore)

Zip extract koro F drive-e: F:\mediq-frontend-v7

```
copy /Y F:\mediq-frontend-v7\main.dart F:\mediq\lib\main.dart
copy /Y F:\mediq-frontend-v7\api_client.dart F:\mediq\lib\api_client.dart
copy /Y F:\mediq-frontend-v7\api_io.dart F:\mediq\lib\api_io.dart
copy /Y F:\mediq-frontend-v7\api_stub.dart F:\mediq\lib\api_stub.dart
set PATH=F:\flutter_windows_3.50.4-stable\flutter\bin;%PATH%
set PUB_CACHE=F:\pub-cache
set GRADLE_USER_HOME=F:\gradle
F:
cd \mediq
flutter build apk --debug
```

APK: F:\mediq\build\app\outputs\flutter-apk\app-debug.apk
Phone-er Download-e copy kore install koro (purono app-er upor-ei hobe).

pubspec.yaml bodlabe na — notun package nai. Internet diye pub get lagbe na.

## Demo flow (supervisor)

1. Splash -> Shuru korun -> Login (demo prefilled) -> Log In
   - Server ghumiye thakle 50 second porjonto lagte pare, message dekhabe.
2. Booking tab -> doctor select (live list) -> Aj/Agamikal -> time -> Payment
3. Payment screen (mock payment, taka katbe na) -> Demo check-in (reception)
   - Token number asbe, jemon C-2
4. Queue tab -> live token, samne koyjon, wait minute (10s por por update)
5. Profile -> Ager Appointment -> live history, booked hole cancel button

## Real vs Mock

Real (live server): login, register, doctor list/search, booking,
appointment history, cancel, check-in token, live queue poll.
Mock: payment (bKash/Nagad), notifications, doctor/reception/admin
console, feedback, forgot password.

## Edge/web run

Edge-e run korle live API cholbe na (dart:io web-e nai), app mock
fallback dekhabe clear message diye. Asol demo phone APK-te.

## Error hole

Android Studio / Command Prompt-er error screenshot pathao.
C drive-e jayga khali rakho, na hole build fail hobe.
