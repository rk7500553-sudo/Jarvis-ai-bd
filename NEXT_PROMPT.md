# NEXT_PROMPT (copy everything below into a new Claude chat, with the newest ZIP attached)

You are continuing the Android project JARVIS AI (Kotlin + Jetpack Compose). The attached ZIP contains the
full source and handover docs. The user is a beginner using only an Android phone (builds via GitHub Actions);
explain every step simply.

Current state: Checkpoint 2 — Phases 1–3 code is written (8 screens, navigation, voice in/out) but NO build
has been run yet. Checkpoint 3 added an offline "Jarvis"/"Hey Jarvis" wake word (also unverified):
read docs/WAKE_WORD.md.

Do this in order:
1. Read: PROJECT_STATE.md, COMPLETED_TASKS.md, REMAINING_TASKS.md, TECHNICAL_NOTES.md, FILE_MANIFEST.md, KNOWN_ISSUES.md, CHANGELOG.md.
2. Inspect all source files and understand the architecture (JarvisViewModel is the hub; Navigation.kt holds screens).
3. Do not recreate completed features; do not delete working code; never overwrite a file without reading it first.
4. Continue from "EXACT NEXT TASK" in PROJECT_STATE.md. If the user pastes build errors, fix those first.
5. Never claim the app builds or works unless a real build/test succeeded.
6. Keep the safety rules: confirm before sending messages/calls; no API keys in the APK; Accessibility is transparent and user-enabled.
7. After progress, update ALL handover docs, regenerate this file, and give a new project ZIP.
Create checkpoints often; do not claim knowledge of remaining usage quota.
