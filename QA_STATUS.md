# MIND Protocol — repair status

This revision was rebuilt from the supplied v20 project archive.

Checks performed:
- 100 Task entries, IDs 1..100.
- 10 chapters x 10 levels.
- Every task has 4 options and one valid option index.
- RU/EN/UZ question and option fields are present.
- Explanations are available through ExplanationBank for all 100 IDs.
- Offline architecture: no INTERNET permission added.
- Java/Kotlin JVM target aligned to 17.
- GitHub Actions workflow included.
- Required answer constraints preserved: 21=Ни один, 31=16, 43=413, 47=4, 94=4556, 99=2nd day of next month.

Important: level 42 is intentionally flagged in the source audit because the Polybius phrase and required answer conflict. It must not be considered final until that one wording/answer pair is reconciled.


## v23 UI / build-hardening update
- Neon sci-fi UI rebuilt to match the supplied MIND Protocol reference: dark navy surfaces, blue/purple/pink glow, rounded cards, progress header, profile/statistics/settings/chapter screens.
- Added four offline mini-games: Color Memory, Find the Odd One, Quick Reaction, Number Chain.
- Kept existing local progression, 100-level TaskBank, RU/EN/UZ UI, timers, memory flow, achievements, reset behavior and local audio.
- GitHub Actions now runs `tools/validate_project.py` before Gradle.
- Validator checks project structure, exactly 100 tasks, 4+ options, valid answer indexes, offline manifest, JVM 17 alignment, AudioManager setter-clash protection, and APK artifact upload.
- Known arithmetic/cipher answer inconsistencies corrected for levels 83, 84, 87, 95, 97 and 100.
- This environment has no Android SDK/Gradle installation, so final APK compilation must still be confirmed by the repository's GitHub Actions run.
