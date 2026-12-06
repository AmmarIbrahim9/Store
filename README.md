# Store

A Flutter shopping demo app. Graduation project.

## What it does

Store opens on a splash screen, then shows a home screen with a teal AppBar titled "Shopping App", a search button, and a 2-column product grid. Products come from a local list in the code, with remote product images. Each product has a favourite heart toggle, and prices are in USD.

## Features

- Splash screen
- Home screen with a product grid
- Search button
- Favourite toggle on products

## Tech stack

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

- Flutter, Dart SDK `>=2.17.6 <3.0.0`
- `dio ^4.0.6`
- `cupertino_icons`

## How to run

```bash
flutter pub get
flutter run
```

## Screenshots

Screenshots to be added.

## Known limitations

- The catalogue is hardcoded: exactly 6 products (Mac $1199, iPhone $999, Smart Watch $129.99, Lenovo laptop $896.40, AirPods $399.99, Headset $255), and all descriptions are lorem ipsum.
- `dio` is in the pubspec, but no API or network call was verified in the files reviewed. This README does not claim a live backend.
- No cart, checkout, or authentication behaviour was verified. Files named `login.dart`, `sign_up.dart`, `Search.dart`, `Description.dart`, `details.dart`, and `splash_screen.dart` exist by name only.
- The old SDK constraint likely needs migration before the app will run on a modern toolchain.
- The `asset/` folder contains only `Logo.png`.
- The only test in the repo is `widget_test.dart`; its contents were not reviewed.
