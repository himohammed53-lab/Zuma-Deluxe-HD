# Developer notes (Android edition)

Notes for continuing work on this fork. The owner works only from a phone, so builds run on
GitHub Actions.

## Build and release
* Every push to `master` builds the APK (`.github/workflows/android.yml`); the artifact is `ZumaHD-APK`.
* To publish a release: run the workflow by hand (Actions → Android APK → Run workflow) and type a
  version in **release** (e.g. `1.0.1`). It needs `docs/release-notes-<version>.md` and creates the
  tag `v<version>` with `ZumaHD.apk` attached. Raise `versionCode` / `versionName` in
  `android/app/build.gradle` first.
* Android project: `android/` (Gradle 8.11.1, AGP 8.7.3, NDK 27.2.12479018, CMake 4 from pip).
  SDL2 Java comes from the submodule `thirdparty/sdl2/android-project`. The native library is `main`.
* `ZumaActivity.java` copies the `content` folders (fonts, images, lang, levels, music, sounds) from
  the APK into internal storage on first run / update, asks for 60 Hz and keeps the screen on.
* Compile with `-fsigned-char` (ARM `char` is unsigned; the level path data needs signed).

## Where things are
| Topic | Files |
|---|---|
| Touch, frame pacing, NEXT / TRY AGAIN | `src/Application.c` (Android reads `SDL_FINGER*` events itself; touch-to-mouse is off) |
| Input state, text input, settings (LANGUAGE) | `src/global/Engine.c` |
| Arabic | `src/global/Lang.c`, translations `tools/ar.tsv` → `tools/make_arabic.py` → `content/lang/ar` (styles: K Kufi, C clear, A always) |
| Arabic button pictures | `tools/make_arabic_buttons.py` → `menu_ar.png`, `gameinterface_ar.png` |
| Arabic name font | `tools/make_arabic_font.py` → `content/lang/ar/font.png` + `font.txt` |
| Accounts, options, dialogs | `src/menu/MenuMgr.c`, `src/menu/Profiles.c` |
| Difficulty table, power-ups, accuracy beam | `src/gameplay/Game.c` (`Game_Init`, `_Game_UpdatePowerUps`) |
| Bonus balls | `src/gameplay/objects/BallChain.c/.h` |
| Bomb | `src/gameplay/objects/Bullet.c`, `Frog.c` (`Frog_DrawBomb`) |
| Locked levels, progress files | `src/gameplay/Level.c` |

## Current game balance (Game_Init)
Values go from level 1 to the last level (t = level / 17):

| | speed | path filled at start | colours | slow near skull |
|---|---|---|---|---|
| Easy | 0.45 → 0.70 | 33% → 42% | 4, 5 from level 10 | 4.5 |
| Medium | 0.55 → 0.85 | 37% → 50% | 4, 5 from level 4 | 4.0 |
| Hard | 0.65 → 0.95 | 40% → 55% | 4, 5 from level 3, 6 from level 9 | 3.0 |
| Extreme | 0.75 → 1.10 | 44% → 60% | +1 per level, max 6 | 2.5 |

Power-ups: first after 6–10 s (hard / extreme 12–16 s); then every 8–12 / 10–15 / 12–18 / 15–22 s;
life on the ball 40 / 40 / 35 / 30 s. Accuracy 20 s, Reverse 1.5 s, Slow 6 s (×0.35),
Bomb radius 145. Near the skull, Reverse and Slow are more likely; never the same twice in a row.

Note: `constrain()` in Game.c wraps to the minimum when above the maximum — don't use it to clamp.

## Rules agreed with the owner
* Never push or build until the owner says "ابنِ" / "ارفع"; batch changes.
* Don't poll builds; the owner watches Actions.
* Send preview pictures for visual changes; change only what is asked.
* Keep the credit: Project Owner & Creator: Muhamed Alzarqi / AI Programming Assistant: Claude (Anthropic) / Created through human-AI collaboration.
