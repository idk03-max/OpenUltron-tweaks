
## Direct Download (Phone — arm64-v8a)

- **File in this repo:** `OpenUltron-tweaks-arm64-debug.apk` (47 MB, stripped debug symbols from `libultron_phone_lib.so`, zipaligned, V3 debug-signed)
- **SHA-256:** `6fd007570b524efc9846089393c04087c864878472f532b7d84ed060768a03c3`
- On Android, open this repo in GitHub → tap `OpenUltron-tweaks-arm64-debug.apk` → **Download raw file**. Uninstall the official OpenUltron app first before installing.

# OpenUltron Custom Tweaks — Status, Patch & Setup Guide

- **Upstream repository:** `https://github.com/codeWithNitish01/OpenUltron`
- **Base commit:** `b17508f` (`b17508f0b3a995313b14b2f9684f09e6c69dfcac`)
- **Patch file:** `ultron-tweaks.patch` (15 files, 52 KB, verified with `git apply --check` on a clean `b17508f` archive)
  - SHA-256: `89982b23f2e4ca177c39fb08568ad5d0e8820917d1d4aed984894da33f454be8`
- **Built Android debug APK (`aarch64`):** `OpenUltron/android/src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk` (154 MB)
  - SHA-256: `dbc3e3d524399d0aee72aa93e37fb2898755940a83b2ac4953887af75c241a31`

> Note: This patch was rebuilt from commit `b17508f` to continue from your Claude conversation (where the earlier `ultron-tweaks.patch` file was not attached and Claude paused after hitting its usage limit).

---

## 1. What You Asked For vs. What Is Included

| Your request | Status | What changed / notes |
| --- | --- | --- |
| Target both **PC and Android** | Done | Updated frontend (`frontend/src`), PC Python (`src/ultron`), and Android Kotlin (`android/src-tauri/gen/android/...`). |
| Keep assistant name & wake word as **Ultron** | Done | Unchanged everywhere. |
| **Native Telugu + English** (everyday Telangana / Andhra style) | Done (with caveat below) | Added `te-IN` (**Telugu + English**) in both desktop Settings (`UltronPage.tsx`) and Android Settings (`PhoneSettings.tsx`), natural Telangana/Andhra system prompt rules + Tenglish detection (`frontend/src/lib/language.ts`), Telugu Unicode speech filtering, browser/Android `te-IN` TTS routing, and PC Edge TTS Telugu voice (`te-IN-MohanNeural`, override via `ULTRON_TELUGU_VOICE`) in `src/ultron/ultron_voice.py`. **Caveat:** `src/ultron/languages/te.json` was intentionally **not** added because repo policy (`src/ultron/languages/README.md`) requires a native Telugu speaker to verify every action/approval phrase (`yes`, `no`, `remember`, `forget`, `remind`) before shipping a pack. How natural the spoken replies sound depends on the AI model and TTS voice installed. |
| **Remove cursor** / no visible dot, **finger-like human movement** | Done | PC red Pilot cursor overlay (`src/ultron/pilot_cursor.py`) is now **hidden by default** (opt back in with `ULTRON_SHOW_CURSOR=1`). On Android (`PilotRules.kt`, `PilotService.kt`), taps land slightly off-center (clamped inside the target, max 20% of half-size / 14 px) with varied tap duration (`55–95 ms`), and swipes follow a gently curved quadratic Bezier path with natural drift and duration (`620–780 ms`). No tap dot is drawn by Pilot (if you see one on Android, turn off **Show taps** in Developer options). The **STOP** bar stays for safety. |
| **Phone lock unlock option** with toggle, word picker (`override` / `open` / `bypass` / `unlock`), PIN/Password choice, and **voice match** (only your voice) | Done with safety boundary | Added **Voice unlock** toggle (default OFF), **Unlock phrase** picker (`Override`, `Open`, `Bypass`, `Unlock`), and **Lock prompt label** (`PIN` / `Password`) in `PhoneSettings.tsx`. Phrase matching (`frontend/src/lib/voiceUnlock.ts`) is strict so normal commands like `"open WhatsApp"` do **not** trigger unlock when `Open` is selected. When linked to a PC with an enrolled WeSpeaker voiceprint, Android records a 2 s clip (`VoicePlugin.recordClip`) and verifies via `/v1/ultron/voice/check?rate=16000&conv=unlock` (**fail-closed** if PC unreachable, clip too short, or voice mismatch). When unlinked or unenrolled, it **honestly falls back to word-only mode** and says so in Settings and in the transcript. On success, it calls Android's `KeyguardManager.requestDismissKeyguard` (`VoicePlugin.requestUnlock`). **Does NOT store, see, transmit, or auto-type any PIN or password.** |
| **App password lock** | Manual only | By design, Pilot never saves, reads, or enters app lock PINs/passwords. Enter them yourself, then tell Ultron to continue. |
| **Compile, test, fix errors, report details** | Done | Python compile + pytest, TypeScript `tsc -b --noEmit`, full Vitest suite, `npm run build:tauri`, Android `aarch64` debug APK build, and Android JVM unit tests all passed. See Section 4. |

---

## 2. Security & Safety Boundaries

1. **No PIN/password storage or auto-typing:** Saving or typing lock credentials would let a voice spoof, recording, bystander, or prompt-injection text on screen unlock your phone or banking/private apps. The `PIN` / `Password` picker is strictly a display label; saying the unlock phrase only brings up Android's own lock-screen prompt where you authenticate directly.
2. **Fail-closed voice verification:** Unlike normal chat voice checking (`voiceCheck.ts`, which fails open so Ultron never goes deaf), `verifyUnlockClip()` in `voiceUnlock.ts` fails **closed** whenever your PC is linked and has an enrolled voice profile.
3. **Unlinked / unenrolled transparency:** If your PC is offline/unlinked or you haven't enrolled your voice yet, Voice unlock explicitly labels itself **Word-only mode** in Settings instead of implying biometric security.
4. **No unverified Telugu approval pack:** `src/ultron/languages/te.json` is left out so unreviewed regexes cannot accidentally approve risky actions (`yes` / `send` / `delete`). Action confirmation phrases stay English/Hindi (`en.json`, `hi.json`) until a native speaker reviews a Telugu pack.
5. **Pilot safety bar preserved:** `PilotService.kt` still stops safely when the screen locks (now explaining to unlock via Android's prompt and tell Ultron to continue) and keeps the **STOP** bar and blocked-app list (`bank`, `wallet`, `upi`, `password`, etc.).

---

## 3. Errors Found & Fixed

| Issue | Where | Status |
| --- | --- | --- |
| Raw `Uint8Array` passed as `fetch()` body (rejected by TypeScript 7 `BodyInit`) — reported in the earlier Claude session | `frontend/src/lib/voiceUnlock.ts` | Fixed: `pcmBody()` copies any typed-array view into a standalone `ArrayBuffer`-backed `Blob` (`application/octet-stream`). |
| Missing `voiceUnlock`, `unlockWord`, `lockType` fields on test fixture — reported in the earlier Claude session | `frontend/src/components/PhoneSettings.test.tsx` | Fixed and added assertions for Telugu + English and Voice unlock controls. |
| `npm install` rejected under npm 12 (`engines` requires `>=11.19.0 <12`) | `frontend/` | Resolved by installing with `npx -y npm@11.19.0 install`. |
| Mock tuple type error in `tsc -b --noEmit` (`TS2352`) | `frontend/src/lib/voiceUnlock.test.ts` | Fixed by typing `fetchMock` parameters `(_url: string, _init: RequestInit)`. |
| `isTelugu` test assertion failed (`'YouTube Music open చేశాను'` has 1/4 = 25% Telugu words, below the 1/3 threshold shared with `isHindi`) | `frontend/src/lib/language.test.ts` | Updated test phrase to `'YouTube Music ఓపెన్ చేశాను'` (2/4 Telugu words), keeping the 1/3 threshold so a single Telugu name in an English sentence stays English. |

---

## 4. Verification Results (All Fresh Runs)

| Check | Command | Result |
| --- | --- | --- |
| Python syntax | `python3 -m py_compile src/ultron/pilot_cursor.py src/ultron/ultron_voice.py tests/test_desktop_language.py tests/test_ultron_tweaks.py` | Passed (`PY_COMPILE_OK`) |
| Python unit tests | `uv run --no-project --with pytest --with numpy --with pillow --with fastapi --with pydantic --with httpx --with starlette env PYTHONPATH=src pytest tests/test_ultron_tweaks.py tests/test_language_packs.py tests/test_desktop_language.py -q` | **33 passed** |
| TypeScript check | `npx tsc -b --noEmit` (in `frontend/`) | **0 errors** (`TSC_OK`) |
| Frontend unit tests | `npx vitest run` (in `frontend/`) | **64/64 files, 659/659 tests passed** |
| Frontend Tauri bundle | `npm run build:tauri` (in `frontend/`) | Passed (`dist/` built, 41 precached entries) |
| Android APK build (`aarch64` debug) | `tauri android build --apk --debug --target aarch64` (JDK 21, SDK `android-37.0`, build-tools `37.0.0`, NDK `27.3.13750724`, Rust `aarch64-linux-android`) | **Passed** (154 MB debug APK; zero Kotlin/Rust errors, only pre-existing deprecation warnings) |
| Android JVM unit tests | `./gradlew :app:testUniversalDebugUnitTest --console=plain` | **36/36 passed** (0 failures, 0 errors, 0 skipped; `PilotRulesTest`: 16/16) |
| Patch cleanliness | `git apply --check /home/antigravity/ultron-tweaks.patch` on clean `b17508f` archive | **Passed** (`PATCH_APPLY_CHECK_OK`, excludes `gradlew` mode and `tsconfig.tsbuildinfo`) |

---

## 5. Files Modified / Added by `ultron-tweaks.patch`

**Modified (12):**
- `frontend/src/lib/language.ts`
- `frontend/src/lib/language.test.ts`
- `frontend/src/components/PhoneSettings.tsx`
- `frontend/src/components/PhoneSettings.test.tsx`
- `frontend/src/pages/UltronPage.tsx`
- `src/ultron/pilot_cursor.py`
- `src/ultron/ultron_voice.py`
- `tests/test_desktop_language.py`
- `android/src-tauri/gen/android/app/src/main/java/com/ultron/phone/PilotRules.kt`
- `android/src-tauri/gen/android/app/src/main/java/com/ultron/phone/PilotService.kt`
- `android/src-tauri/gen/android/app/src/main/java/com/ultron/phone/VoicePlugin.kt`
- `android/src-tauri/gen/android/app/src/test/java/com/ultron/phone/PilotRulesTest.kt`

**Added (3):**
- `frontend/src/lib/voiceUnlock.ts`
- `frontend/src/lib/voiceUnlock.test.ts`
- `tests/test_ultron_tweaks.py`

---

## 6. Install & Build Instructions

### PC (Windows, after installing `uv` and Node.js 22.22+)

```powershell
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
git checkout b17508f
git apply path\to\ultron-tweaks.patch
uv sync --extra desktop --extra voice --extra ultron-desktop --extra browser
cd frontend
npx -y npm@11.19.0 install
cd ..
"Start Ultron.cmd"
```

For Telugu speech input on PC, add these lines to `C:\Users\<you>\.openjarvis\cloud-keys.env`:

```env
ULTRON_STT_LANGUAGE=te
ULTRON_DESKTOP_STT=small
```

Optional PC environment flags:
- `ULTRON_SHOW_CURSOR=1` — bring back the red Pilot cursor overlay on Windows.
- `ULTRON_TELUGU_VOICE=te-IN-ShrutiNeural` — override the default `te-IN-MohanNeural` Edge TTS voice.

### Android

- **Important:** Uninstall the official OpenUltron APK first (debug builds use a different signing key and cannot overwrite the official app).
- **Pre-built here:** `OpenUltron/android/src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk`
- **To build it yourself:** Requires JDK 21 (or 17+), Android SDK (`platforms;android-37.0`, `build-tools;37.0.0`, `ndk;27.3.13750724`), and Rust target `aarch64-linux-android`:

```bash
cd frontend && npm run build:tauri
cd ../android && ../frontend/node_modules/.bin/tauri android build --apk --debug --target aarch64
```

(On Linux/macOS, ensure `ANDROID_HOME`, `NDK_HOME`, and `chmod +x src-tauri/gen/android/gradlew` are set.)

---

## 7. Still Needs Real-Device Testing

Because no physical Android phone or emulator was connected here, treat these runtime paths as **compiled & unit-tested, not device-verified**:

1. **Voice unlock testing order:**
   - First test with **Voice unlock OFF** to confirm normal listening/commands are unchanged.
   - Next test **word-only mode** (unlinked PC or no voice profile enrolled) and verify Android's unlock prompt opens and `"open WhatsApp"` does **not** trigger it.
   - Finally test **PC voice-match mode** (linked over Tailscale with an enrolled voice profile on your PC) — verify microphone handoff timing between `SpeechRecognizer` finishing and `AudioRecord` capturing the 2-second clip.
2. **Screen lock while Pilot runs:** `PilotService` stops safely when Android locks (and tells you to unlock and continue). Verify how your specific phone/OEM lock screen behaves with `KeyguardManager.requestDismissKeyguard`.
3. **Telugu speech & TTS quality:** Confirm Google/Samsung Telugu (`te-IN`) speech recognition and voice pack are downloaded on your phone, and check phrasing naturalness with your chosen AI model.
4. **Windows PC runtime:** The PC red cursor hiding and Edge TTS Telugu routing were unit-tested on Linux, not run interactively on Windows.
