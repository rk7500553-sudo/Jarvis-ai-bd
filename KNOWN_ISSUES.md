# KNOWN_ISSUES
- **No build has ever been run.** Checkpoint 1 and 2 code is unverified. Possible failures: version mismatches,
  a wrong import, or icon vector errors. Fix workflow: copy the red error lines from the GitHub Actions log into Claude.
- Chat screen: with the keyboard open there may be an extra gap above the keyboard (bottom bar padding + IME padding). Cosmetic.
- Bangla recognition needs Google speech services; offline Bangla only works if the language pack is downloaded.
- Bangla TTS needs a Bangla voice installed (Settings › Text-to-speech output). App shows a message if missing.
- Task Queue and History show DEMO data only; nothing is executed yet.
- History is in memory only (lost when app closes) until Phase 8.
- `getPackageInfo(String, Int)` is deprecated on API 33+ (warning only).
- Future risk: Accessibility automation fragile across Messenger/WhatsApp updates; Android 16 background restrictions (mic and activity starts from background are blocked — keep listening foreground-only).
- Wake word is untested. vosk-android 0.3.75 may have 16 KB page-size problems on some devices. APK is much larger (model).
