# Flutter Lab 2: Dart and Your First Screens

**Author:** Ashuembom Alpha Mbicho
**Course:** Introduction to Mobile Application Development
**Project:** `my_first_app`

This repository documents my work on Lab 2. In it I practised Dart, built my first Flutter screens, deliberately caused and fixed a layout overflow, and used Flutter DevTools to inspect the widget tree.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Windows | Operating system |
| Visual Studio Code | Code editor |
| Flutter SDK (`C:\src\flutter`) | Framework for building the app |
| Dart | Programming language |
| Google Chrome | Running and previewing the app |
| VS Code terminal (PowerShell) | Running Flutter and Git commands |
| Flutter DevTools | Inspecting widgets, sizes and constraints |
| Git | Version control |
| DartPad | Practising Dart exercises |

Run the app with:

```bash
flutter run -d chrome
```

## Project Structure

```text
my_first_app/
├── lib/
│   ├── main.dart            # App entry point, ListView screen
│   └── profile_card.dart    # Profile Card widget
├── screenshots/             # Images used in this README
└── README.md
```

---

## 1. Setting Up the Environment

I located the Flutter SDK on my machine and opened the default project in VS Code. The starter `main.dart` contains `MyApp` (a `StatelessWidget`) and `MyHomePage` (a `StatefulWidget`).

![Flutter SDK folder](screenshots/03-flutter-sdk-folder.jpg)
*Flutter SDK folder at `C:\src\flutter`.*

![Default main.dart in VS Code](screenshots/02-vscode-default-main.jpg)
*The starter `main.dart` opened in VS Code.*

I then ran the app in Chrome from the VS Code terminal. The terminal shows the debug service and DevTools URLs that I used later in the Inspector task.

![flutter run -d chrome in the terminal](screenshots/05-flutter-run-chrome-terminal.jpg)
*`flutter run -d chrome` starting the app.*

![My First App welcome screen](screenshots/07-welcome-screen.jpg)
*The first screen: "Welcome to My First App!" with a blue AppBar.*

![My First App, earlier run](screenshots/04-first-app-running.jpg)
*An earlier run of the same screen.*

---

## 2. Dart Practice (DartPad)

### Question 2: Nullable types

I wrote `String? findTown(String code)`. It returns a town name for a known code (`YDE` → Yaounde, `DLA` → Douala, `BDA` → Bamenda) and `null` for an unknown one. In `main()` I used the null-coalescing operator `??` to supply a fallback value, `'Unknown town'`.

```dart
String? findTown(String code) {
  if (code == 'YDE') {
    return 'Yaounde';
  } else if (code == 'DLA') {
    return 'Douala';
  } else if (code == 'BDA') {
    return 'Bamenda';
  } else {
    return null;
  }
}

void main() {
  print(findTown('YDE') ?? 'Unknown town');
  print(findTown('DLA') ?? 'Unknown town');
  print(findTown('XXX') ?? 'Unknown town');
}
```

Output: `Yaounde`, `Douala`, `Unknown town`.

![DartPad findTown output](screenshots/01-dartpad-findtown.jpg)

> The other Dart exercises (named parameters, list operations with `where`/`map`/`fold`, and the `Product` class with an async function) are part of the lab, but their screenshots are not included here.

---

## 3. Question 5: Profile Card Screen

I created `lib/profile_card.dart` and placed the `ProfileCard` widget inside a `Scaffold` in `main.dart`, with an AppBar titled "My Profile Card" (blue background, white text).

![main.dart using ProfileCard](screenshots/09-main-dart-profile-card-code.jpg)
*`main.dart` with a `Scaffold`, `AppBar` and `Center(child: ProfileCard())`.*

The first version shows an avatar, my name, "Computer Science Student" and a welcome message.

![Basic Profile Card](screenshots/06-profile-card-basic.jpg)

I then extended the card with an email row, a course row and a "View Profile" button.

![Extended Profile Card](screenshots/08-profile-card-extended.jpg)

### A bug I hit along the way

While editing I got compile errors in the terminal (`Expected ';' after this` and `Unexpected token ';'`) caused by mismatched brackets. Fixing the bracket placement made the app build again.

![Syntax error in terminal](screenshots/10-syntax-error-terminal.jpg)

---

## 4. Question 6: ListView.builder

I built "My Learning List" using `Scaffold`, `AppBar` and `ListView.builder`. It displays three learning interests:

1. Flutter Development
2. Dart Programming
3. Mobile App Design

Each item is a `Card` containing a `ListTile` with a numbered `CircleAvatar`, a subtitle and a trailing arrow icon.

![ListView.builder screen](screenshots/11-listview-builder.jpg)

---

## 5. Question 7: Row Overflow and `Expanded`

### The problem

I changed each `ListTile` title into a `Row` holding a long `Text` and a star `Icon`. Because the text had no size limit, it ran past the edge of the screen and Flutter showed the yellow-and-black **"RIGHT OVERFLOWED BY … PIXELS"** warning.

![Row overflow](screenshots/12-row-overflow.jpg)

An intermediate version with shorter text fit on one line.

![Row with shorter text](screenshots/13-row-shorter-text.jpg)

### The fix

Wrapping the `Text` in `Expanded` makes it take only the space left over in the `Row`, so the text wraps onto several lines and the star stays visible.

```dart
title: Row(
  children: [
    Expanded(
      child: Text(
        'Flutter Development is an exciting journey into technology. '
        'Learning Dart and building mobile applications is an amazing experience. '
        'Programming helps us create innovative solutions for the future.',
        style: const TextStyle(fontWeight: FontWeight.bold),
      ),
    ),
    const Icon(Icons.star),
  ],
),
```

The overflow warning is gone and the text wraps correctly.

![Overflow fixed with Expanded](screenshots/14-overflow-fixed-expanded.jpg)

**What I learned:** a `Row` gives its children unlimited width, so a long `Text` can overflow. `Expanded` gives that child a bounded width inside the `Row`.

---

## 6. Question 8: Flutter Inspector

I opened DevTools from VS Code (`Ctrl + Shift + P` → `Dart: Open DevTools`) and connected it to the running app using the Dart VM Service URL from the terminal.

![DevTools home page](screenshots/15-devtools-home.jpg)

In the **Flutter Inspector**, the widget tree shows `MyApp` → `MaterialApp` → `Scaffold` → `ListView` → `Card` → `ListTile` → `CircleAvatar` / `Row` → `Expanded` → `Text` / `Icon`. The `Expanded` widget from my fix is visible in the tree.

I selected the `ListView` and recorded its properties:

| Property | Value |
|----------|-------|
| Height | 577.0 |
| Width | 1366.0 |
| Top padding | 56.0 |
| Scroll direction | vertical |
| Padding | `EdgeInsets.all(15.0)` |

The 56.0 top padding matches the height of the `AppBar` above it, shown in the layout diagram as `CustomMultiChildLayout`.

![Flutter Inspector with ListView selected](screenshots/16-flutter-inspector.jpg)

---

## 7. Git Workflow

I used Git to save milestones, staging only the files for each task instead of everything:

```bash
git status --short
git add lib/main.dart
git commit -m "Fix Row overflow using Expanded"
git log -1 --oneline
```

---

## 8. Question 9: Team Project Main Screen

*In progress.* This is a static main screen for the team project, built from the widgets covered in the chapter, then committed and pushed.

---

## Summary

In this lab I:

- Wrote Dart code with nullable types and the `??` operator.
- Built a Profile Card screen and a `ListView.builder` list in Flutter.
- Caused and fixed a Row overflow using `Expanded`.
- Used Flutter DevTools to inspect the widget tree, size and padding.
- Used Git to save my progress.
