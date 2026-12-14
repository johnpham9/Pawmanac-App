# Pawmanac

A private pet care log for iPhone and iPad, by Luminae Crown Studio LLC.

Everything stays on the device: no accounts, no ads, no analytics, no network code and no third-party packages.

## Features

- Pet profiles for dogs, cats, rabbits, birds, reptiles, fish, horses, small mammals and others
- Quick logging of feedings, walks, potty breaks, grooming, symptoms and notes, with a timeline
- Today screen with daily goals and streaks
- Medication schedules, dose history and local reminders with a "Mark Given" action
- Health records with due dates, vet visits and vet contacts
- Photo, PDF and scanned document attachments
- Weight charts in kg or lb
- Emergency card
- PDF vet report and Home Screen widgets (paid unlock)
- Backup and restore through the Files app

## Free and paid

The free version supports one pet with all core features. A one-time purchase (`com.luminaecrown.pawmanac.unlock`, $3.99 US) adds unlimited pets, PDF vet reports and widgets. There is no subscription.

## Requirements

- iOS or iPadOS 18.0 or later
- Xcode with Swift 6
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) to generate the project

## Getting started

`project.yml` is the source of truth. The `.xcodeproj` is generated and not committed, so don't edit it by hand.

```bash
xcodegen generate
```

```bash
open Pawmanac.xcodeproj
```

To run on a device, choose your team under Signing & Capabilities for both the `Pawmanac` and `PawmanacWidget` targets. Set `DEVELOPMENT_TEAM` in `project.yml` to keep it after regenerating.

## Testing

Press Cmd-U in Xcode, or run:

```bash
xcodebuild test -project Pawmanac.xcodeproj -scheme Pawmanac -destination 'platform=iOS Simulator,name=iPhone 17'
```

The live StoreKit test can occasionally hang on the first run after a simulator is booted or erased. Run the tests again if it does.

The document scanner, widgets with a signed App Group, reminders on a locked device and real purchases need checking on a physical device.

## Debug tools

Debug builds add a **Debug Demo** screen in Settings for loading sample data and testing purchases. It is not included in Release or App Store builds.

## Project layout

| Folder | Contents |
|---|---|
| `App` | App entry point and root view |
| `Features` | Screens, grouped by feature |
| `Views` | Shared views and styling |
| `Models` | SwiftData models and value types |
| `Services` | Scheduling, notifications, backup, reports and purchases |
| `Widget` | Home Screen widget extension |
| `Resources` | Assets, privacy manifest and local StoreKit configuration |
| `Config` | Generated Info.plist and entitlement files |
| `Tests` | Unit tests |

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Disclaimer

Pawmanac is a record-keeping app. It does not give veterinary advice, diagnosis or treatment recommendations.

Copyright © 2026 Luminae Crown Studio LLC. All rights reserved.
