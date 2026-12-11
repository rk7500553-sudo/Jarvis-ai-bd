# CHANGELOG
## 0.3.0 (Checkpoint 2: Phases 2–3)
- Added 8 screens: Home, Voice, Chat, Task Queue, Task History, Settings, AI Configuration, Permissions.
- Added simple navigation with bottom bar and Back button support (Navigation.kt).
- Replaced Phase 1 placeholder HomeScreen with real Home screen.
- Added JarvisViewModel, SettingsStore, UI models, shared components (animated orb).
- Added SpeechManager (Bangla/English) and TtsManager; RECORD_AUDIO permission; <queries> for speech/TTS services.
- MainActivity now uses enableEdgeToEdge() and JarvisRoot.
- Dependencies: + material-icons-core, + lifecycle-viewmodel-compose 2.8.6. versionCode 3 / 0.3.0.
## 0.1.0 (Phase 1)
- Initial project skeleton, theme, Task model, CI workflow, handover system.

## 0.4.0 - 2026-12-11
- Offline wake word, wake settings, privacy mode, matcher tests (unverified).
