# Task-Flow

Task-Flow is an on-device iOS task manager built with SwiftUI, SwiftData, EventKit, Speech, FoundationModels, and WidgetKit. It targets iOS 27.0 and is written in Swift 6.0 with strict concurrency and no external dependencies.

## Features

- **Natural-language task capture** (`NaturalLanguageParser`, `NaturalLanguageInputBar`): Free-form input with a live due-date preview pill. Extracts the first date (`NSDataDetector`), trailing notes (e.g. after `regarding` or `notes:`), whole-word priority keywords (high/medium/low) and recurrence phrases (e.g. `daily`, `weekdays`, `every other week`, `every 3 days`, `every monday`, `monthly`), and strips those tokens and common filler prefixes (e.g. `remind me to`, `todo:`) from the title.
- **On-device Apple Intelligence cataloging** (`TaskIntelligenceService`, `TagStore`): After saving a task, `InboxViewModel` runs `TaskIntelligenceService.catalog` when `SystemLanguageModel.default.availability` is `.available`. Guided generation (`@Generable` / `@Guide`) proposes a cleaned title, priority, project (from up to 24 existing projects) and 2–4 tags; `TaskIntelligenceService.resolve` validates them in Swift, and `InboxViewModel` applies priority only when the parser left it at `.none` and stores tags through `TagStore.apply`.
- **On-device voice dictation** (`VoiceTaskService`, `VoiceInputButton`): Streams microphone audio via `AVAudioEngine` / `AVAudioConverter` into `SpeechAnalyzer` and `SpeechTranscriber`. `VoiceInputButton` stays enabled while speech authorization is `.notDetermined` so the first tap requests permissions and triggers `AssetInventory` model download; thereafter it is disabled when denied/restricted, downloading (`isInstallingModel`), or not ready (`!isOnDeviceReady`).
- **Grouped Smart Inbox & task editing** (`SmartInboxView`, `TaskGrouping.swift`, `TaskRowView`, `TaskEditView`, `RecurrenceRule`): Groups active tasks via `groupTasksBySection` into `Overdue`, `Today`, `Tomorrow`, `Later`, and `Someday` (`TaskSection`), hiding empty sections. Task cards support tap and leftward swipe-to-complete, `PriorityBadge`, a pulsing sparkle while cataloging, and up to two `TagChip` views. Tapping a card opens `TaskEditView` with `@State` drafts (`Cancel` discards, `Save` commits) for title, notes, due date/time, priority, recurrence (`Never`, `Daily`, `Weekdays`, `Weekly`, `Monthly`, `Yearly`), and deletion. Completing a recurring task spawns its next occurrence (`Task.makeNextOccurrence`) and records `spawnedSuccessorID` so un-completing deletes the spawned chain.
- **Projects & Completed tabs** (`ProjectsView`, `ProjectDetailView`, `ProjectEditView`, `CompletedTasksView`): Two-column project grid with hex colors, SF Symbols, and pending counts; project creation, editing, and deletion (`.nullify` preserves tasks); per-project views with dated pending sections plus `Completed`. The `Done` tab groups completed tasks via `groupCompletedTasks` into `This Week` (7 days) and `Earlier` with timestamps and restore.
- **Calendar event sync & enrichment** (`EventKitService`, `EventKitWriter`, `CalendarSyncService`, `CalendarManager`, `IntelligenceEnricher`): On creating a dated task, saving in `TaskEditView`, or spawning a recurring successor, `CalendarSyncService.sync(task:)` builds a `Sendable` `EventDraft` enriched by `IntelligenceEnricher` on `@MainActor` for `EventKitWriter.upsert(_:)`. `IntelligenceEnricher` scans `title + " " + notes` with `NLTagger` (place name -> `location`, personal names -> `With: ...` in `EKEvent.notes`) and a duration regex (default 1h), and scans `task.notes` only with `NSDataDetector` for the first URL. On deleting a task/subtask tree (`removeSyncTree`), clearing a due date, or deleting a recurring successor chain, `CalendarSyncService.deleteEvent(for:)` passes `task.eventKitIdentifier` directly to `EventKitWriter.remove(identifier:)`.
- **Home Screen & Lock Screen widget** (`TaskFlowWidgetExtension`): Configurable `Today's Tasks` widget (`TodayTasksWidget`) for `systemSmall`, `systemMedium`, `systemLarge`, `systemExtraLarge`, `systemExtraLargePortrait`, `accessoryRectangular`, and `accessoryCircular`, with `ProjectFilterIntent` and `taskflow://task/<uuid>` deep links (`TaskDeepLink`, `DeepLinkCoordinator`).

## Privacy & Network Behavior

- **Zero networking & on-device inference**: No `URLSession`, sockets, analytics, or remote endpoints exist. `SpeechAnalyzer` / `SpeechTranscriber` have no server path, and `TaskIntelligenceService` uses `SystemLanguageModel.default` (never `PrivateCloudComputeLanguageModel`) with prompts capped at 1,000 characters inside `<input>` tags (`</input>` escaped). `PrivacyInfo.xcprivacy` and `Widget/PrivacyInfo.xcprivacy` set `NSPrivacyTracking = false` and `NSPrivacyCollectedDataTypes = []`; the app manifest declares `NSPrivacyAccessedAPICategoryUserDefaults` (`CA92.1`).
- **Local storage & `Info.plist`**: SwiftData stores `TaskFlow.store` in the App Group container alongside `widget-snapshot.json`. `Task-Flow/Info.plist` and `project.yml` declare `NSCalendarsFullAccessUsageDescription`, `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`, and the `taskflow` URL scheme (`CFBundleURLTypes`). See [PRIVACY.md](PRIVACY.md).

## Tech Stack

| Layer | Technology / Version |
|---|---|
| Language / Target | Swift `6.0` (`SWIFT_STRICT_CONCURRENCY: complete`), iOS `27.0` (`IPHONEOS_DEPLOYMENT_TARGET: 27.0`) |
| Xcode / Project | Xcode `27.0` (`xcodeVersion: "27.0"`, XcodeGen `project.yml`) |
| UI & Persistence | SwiftUI, `@Observable`, Nocturne theme (`Theme.swift`), SwiftData (`@Model`, `#Index`, `#Predicate`) |
| On-Device AI & NLP | `FoundationModels` (`SystemLanguageModel.default`, `@Generable`, `@Guide`), `NaturalLanguage` (`NLTagger`), `NSDataDetector` |
| Voice & Calendar | `Speech` (`SpeechAnalyzer`, `SpeechTranscriber`, `AssetInventory`), `AVFoundation` (`AVAudioEngine`), `EventKit` (`EKEventStore`) |
| Widget & Intents | `WidgetKit`, `AppIntents` (`WidgetConfigurationIntent`, `AppEntity`, `EntityQuery`), zero external dependencies |

## Requirements

- macOS with **Xcode 27.0+** and **iOS 27.0 SDK**.
- Device or simulator running **iOS 27.0+**:
  - **Task cataloging**: Apple Intelligence-eligible device with Apple Intelligence enabled.
  - **Voice dictation**: **Physical device** (iOS Simulator has no `SpeechTranscriber` assets in `AssetInventory`), microphone/speech permissions, and an installed locale speech model.
- Apple Developer account for signing the app, widget extension, and shared App Group.
- Optional: [XcodeGen](https://github.com/yonaskolb/XcodeGen) to regenerate `Task-Flow.xcodeproj` from `project.yml`.

## Build, Run, Test & Lint

```bash
xcodebuild -project Task-Flow.xcodeproj -scheme Task-Flow \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

1. **Signing & identifiers**: Select your team (`DEVELOPMENT_TEAM`) and, if needed, update the bundle identifiers (`bundleIdPrefix` / `PRODUCT_BUNDLE_IDENTIFIER`) for `Task-Flow` and `TaskFlowWidgetExtension` in `project.yml` (or Xcode target settings).
2. **App Group**: If changing the App Group identifier, update `App/TaskFlow.entitlements`, `Widget/TaskFlowWidget.entitlements`, and `AppGroup.identifier` in `Shared/TaskFlowSharedStore.swift`.
3. **XcodeGen**: Edit `project.yml` before running `xcodegen generate` (overwrites manual edits in `Task-Flow.xcodeproj`), then open `Task-Flow.xcodeproj` and press `Cmd+R`.
4. **Tests & linter**: No test target or linter configuration exists yet.

## Project Structure

```text
App/         TaskFlowApp.swift (AppServices, @main), DeepLinkCoordinator.swift, TaskFlow.entitlements
Models/      Task.swift, Project.swift, Tag.swift, Priority.swift, RecurrenceRule.swift
ViewModels/  InboxViewModel.swift, TaskGrouping.swift (TaskSection, DatedTaskGroup, groupTasksBySection, CompletedSection, CompletedGroup, groupCompletedTasks)
Views/       Inbox/SmartInboxView.swift; Projects/{ProjectsView,ProjectDetailView,ProjectEditView}.swift; Completed/CompletedTasksView.swift; Tasks/{TaskRowView,TaskEditView}.swift; Components/{RootTabView,NaturalLanguageInputBar,VoiceInputButton,PriorityBadge,GlassCard,ScreenHeader}.swift
Services/    EventKitService.swift (EventDraft, EventKitWriter), CalendarSyncService.swift, CalendarManager.swift, NaturalLanguageParser.swift, IntelligenceEnricher.swift, TaskIntelligenceService.swift, TagStore.swift, VoiceTaskService.swift, WidgetSnapshotPublisher.swift
Shared/      TaskFlowSharedStore.swift (AppGroup, TaskFlowContainer, TaskDeepLink), TaskFlowWidgetSnapshot.swift (WidgetSnapshot, WidgetTask, WidgetProject, WidgetSnapshotStore)
Widget/      TaskFlowWidgetBundle.swift, TodayTasksWidget.swift, TodayTasksWidgetView.swift, ProjectFilterIntent.swift, Info.plist, PrivacyInfo.xcprivacy, TaskFlowWidget.entitlements
Extensions/  Theme.swift, Color+Hex.swift
Resources/   Assets.xcassets (AppIcon)
Task-Flow/   Info.plist
```

## Key Design Decisions

- **`@MainActor` SwiftData isolation**: `@Model` objects and `ModelContext` stay on `@MainActor`; background I/O uses `Sendable` value snapshots (`EventDraft`, `WidgetSnapshot`).
- **Widget JSON snapshot bridge (`WidgetSnapshotStore`)**: The widget never opens SwiftData. On leaving `.active`, `WidgetSnapshotPublisher` writes `widget-snapshot.json` (top 12 pending today tasks, up to 24 projects) to the App Group container and reloads timelines.
- **Store fallback & widget setup state**: If `TaskFlowContainer.makeForApp()` cannot open the App Group store, the app logs a critical/fault error and falls back to an in-memory `ModelContainer`. The widget reads `WidgetSnapshotStore.read()` and shows `"Open Task Flow once to set up the widget."` (`loadError`) when `widget-snapshot.json` is absent or unreadable.
- **Nocturne dark-mode theme (`Theme.swift`)**: Forces `.preferredColorScheme(.dark)` on a pure black (`#000000`) background with frosted cards (`GlassCard`) and Nocturne blurple accent (`#9184D9`).

## Known Limitations

- **Unwired model/service capabilities**: `Task.subtasks` / `Task.parentTask` (`deleteRule: .cascade`) have no UI for creating or showing subtasks (so `CalendarManager.removeSyncTree(for:)`, which runs on task deletion, only ever removes the root task's event); `TaskEditView` has no project or tag picker (assigned only by `TaskIntelligenceService`); and `CalendarManager`'s `importCalendarEvents`, `detectConflicts`, `syncAllTasks`, and `selectedCalendarIdentifier` / `availableCalendars` are not wired to any view.
- **Calendar sync on completion & cataloging**: Completing a non-recurring task does not update or remove its `EKEvent`. Also, `InboxViewModel.commitTask()` syncs a new task to EventKit before `TaskIntelligenceService` runs and does not re-sync afterward, so the initial `EKEvent` keeps the pre-catalog title and priority until saved in `TaskEditView`.
- **Voice button state & SDK warning**: While `.notDetermined`, `VoiceInputButton`'s accessibility/help text reflects `!isOnDeviceReady` until the first tap. `VoiceTaskService.requestPermission()` ignores `AVAudioApplication.requestRecordPermission()`, so denied microphone access is not surfaced via `unavailableReason`. Also, `AVAudioNode.installTap(onBus:bufferSize:format:block:)` emits an iOS 27 SDK deprecation warning because the Swift overlay lacks the throwing replacement.
- **Widget filtering & deep-link tab routing**: `ProjectFilterIntent` filters the pre-published top-12 today tasks in `widget-snapshot.json`. Tapping a widget task opens `TaskEditView` in `SmartInboxView`, but `RootTabView` does not switch to `Inbox` if `Projects` or `Done` is active.

## License

All rights reserved. No license is granted.
