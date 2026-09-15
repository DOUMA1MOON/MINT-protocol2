# MIND Protocol 20.0 — TOA Final Hardened QA

Offline Android intellectual game, 100 levels, 10 chapters, RU/EN/UZ localization, persistent local profile/settings/progress, TOA splash/logo, SoundPool SFX and looping local music.

## Final hardening
- Nickname persists across app restarts and is preserved by progress reset.
- Language persists across app restarts; all task content has RU/EN/UZ variants, including memory reveal text.
- Music/SFX toggles and independent volume controls persist locally.
- Timer uses an absolute SystemClock.elapsedRealtime() deadline; background time counts down and expired tasks resolve as timeout on return.
- Double-answer protection and active-task identity protection.
- Save values are sanitized on load; contiguous progression is recomputed from completed levels.
- XP is awarded only for first successful completion of a level.
- Achievements are persistent and duplicate-safe.
- Audio resources are released with Activity lifecycle.
- No INTERNET permission.
- Material 3, compile/target SDK 36, minSdk 26.
- Final chapter tasks 91–100 were rechecked and strengthened; every task has exactly one indexed correct answer and a localized explanation.

## Build
Open the project in Android Studio and build the debug APK. A full Android SDK/Gradle toolchain is not available in the generation environment, so this archive is source-complete but the APK is not prebuilt here.

## Reset semantics
Reset clears game progress, scores, XP, streaks, achievements and per-level results. It preserves the user profile and preferences: nickname, selected language, music/SFX state, volume settings, and 16+ confirmation.


## GitHub build
The repository includes `.github/workflows/build.yml`. Upload the CONTENTS of this project folder to the repository root (the `app` folder must be directly at root level).
