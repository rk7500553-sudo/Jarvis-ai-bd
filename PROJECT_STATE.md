# PROJECT_STATE

- **Project:** JARVIS AI
- **Objective:** Native Android voice assistant (Bengali/English) that splits complex commands into
  tasks and executes them sequentially with confirmation, verification and recovery.
- **Phase:** Checkpoint 2 — Phases 2 (UI) and 3 (Voice) code written. Build NOT yet verified.
- **User:** beginner, Android phone only (iQOO Z11 Turbo, Android 16, 12GB). Builds via GitHub Actions.

## Architecture (package com.jarvis.ai)
- `MainActivity` → `ui/Navigation.kt` (`JarvisRoot`): Scaffold + bottom bar + simple back stack
  (no navigation library). 8 screens in `ui/*Screen.kt`.
- `ui/JarvisViewModel.kt`: single shared AndroidViewModel. Holds settings, chat, task queue (demo),
  history (demo, in memory), and owns SpeechManager + TtsManager.
- `ui/components/Components.kt`: GlowCard, JarvisOrb (animated), StatusChip, ChoicePill, NavRow, etc.
- `ui/state/UiModels.kt`: VoiceLanguage, ChatMessage, HistoryEntry, AppSettings.
- `data/SettingsStore.kt`: non-secret settings in SharedPreferences.
- `voice/SpeechManager.kt` (SpeechRecognizer, bn-BD/en-US, partial results, offline preference),
  `voice/TtsManager.kt` (TextToSpeech).
- `core/model/Task.kt`: Task, TaskPlan, enums.
- Not yet: `ai/` (Phase 4), `offline/` (5), `automation/` (6), `engine/` (7), Room `data/db` (8).

## Wake word (checkpoint 3, unverified)
`voice/WakeWordService.kt` (mic foreground service, Vosk), `voice/WakeLogic.kt` (matcher, shared state,
`CommandBrain` placeholder), `ui/WakeWordSettings.kt`. vosk-android 0.3.75, jna 5.18.1, arm64 only;
model downloaded by CI. Details and tests: docs/WAKE_WORD.md.

## Technologies and versions
Gradle 8.9 (CI), AGP 8.7.3, Kotlin 1.9.24, Compose compiler 1.5.14, Compose BOM 2024.09.03,
Material3 + material-icons-core (BOM), activity-compose 1.9.2, lifecycle-runtime-ktx 2.8.6,
lifecycle-viewmodel-compose 2.8.6, coroutines 1.8.1, minSdk 26, target/compileSdk 35, JDK 17.

## Completed (code written, unverified)
Phase 1 skeleton; Phase 2 all 8 screens; Phase 3 speech recognition + TTS + mic permission flow.

## Currently working (verified): nothing yet — no build has been run.
## Incomplete: AI (4), offline engine (5), accessibility automation (6), task engine (7), Room DB (8), testing (9), packaging (10).
## Last completed task: Phase 3 code (voice) written.
## EXACT NEXT TASK
Run the GitHub Actions build. Fix any compile errors. Then run the docs/WAKE_WORD.md phone tests. Install the APK and run the Phase 2/3 tests in
REMAINING_TASKS.md section 0. Only then start Phase 4 (AI integration).
