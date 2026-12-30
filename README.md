## Direct Download (Phone — arm64-v8a)

- **File in this repo & `v1.0.0-tweaks` Release Assets:** `OpenUltron-tweaks-arm64-debug.apk` (47 MB, stripped debug symbols from `libultron_phone_lib.so`, zipaligned, V3 debug-signed)
- **SHA-256:** `32c4fd28a788ef046f497682a9820e7da7621cf0cb2093ece74ea14c1ec73e3f`
- Uninstall the official OpenUltron app (or any earlier build with a different signing key) before installing.

---

# OpenUltron Custom Tweaks — Status, Patch & Setup Guide

- **Custom repo / GitHub ID:** `https://github.com/idk03-max/OpenUltron-tweaks` (`idk03-max`)
- **Upstream repository:** `https://github.com/codeWithNitish01/OpenUltron`
- **Base commit:** `b17508f` (`b17508f0b3a995313b14b2f9684f09e6c69dfcac`)
- **Patch file:** `ultron-tweaks.patch` (18 files, 76 KB, verified with `git apply --check` on a clean `b17508f` archive)
  - SHA-256: `d31d53eaa883fdf36bd00fa04df25b3aa6b34d19dcebc541dfb071dfb10b162d`

---

## 1. What Is Included

| Request / Issue | Status | What changed / notes |
| --- | --- | --- |
| Target both **PC and Android** | Done | Updated frontend (`frontend/src`), PC Python (`src/ultron`), and Android Kotlin (`android/src-tauri/gen/android/...`). |
| Keep assistant name & wake word as **Ultron** | Done | Unchanged everywhere. |
| **Native Telugu + English** (everyday Telangana / Andhra style) | Done (with caveat below) | Added `te-IN` (**Telugu + English**) in both desktop Settings (`UltronPage.tsx`) and Android Settings (`PhoneSettings.tsx`), natural Telangana/Andhra system prompt rules + Tenglish detection (`frontend/src/lib/language.ts`), Telugu Unicode speech filtering, browser/Android `te-IN` TTS routing, and PC Edge TTS Telugu voice (`te-IN-MohanNeural`, override via `ULTRON_TELUGU_VOICE`) in `src/ultron/ultron_voice.py`. `src/ultron/languages/te.json` was intentionally left out until a native Telugu speaker reviews every action phrase (`yes`, `no`, `remember`, `forget`, `remind`). |
| **Remove cursor** / **finger-like human movement** | Done | PC red Pilot cursor overlay (`src/ultron/pilot_cursor.py`) is **hidden by default** (`ULTRON_SHOW_CURSOR=1` to re-enable). On Android (`PilotRules.kt`, `PilotService.kt`), taps land slightly off-center with varied duration (`55–95 ms`), and swipes follow gentle quadratic Bezier curves (`620–780 ms`). Pilot draws no tap dot (turn off **Show taps** in Developer options if visible); the **STOP** bar stays. |
| **Safe voice-gated phone unlock** | Done with safety boundary | Added **Voice unlock** toggle (default OFF), **Unlock phrase** picker (`Override`, `Open`, `Bypass`, `Unlock`), and **Lock prompt label** (`PIN` / `Password`) in `PhoneSettings.tsx`. Strict matching ignores normal commands like `"open WhatsApp"`. When linked to a PC with an enrolled WeSpeaker voiceprint, Android records a 2 s clip (`VoicePlugin.recordClip`) and verifies via `/v1/ultron/voice/check?rate=16000&conv=unlock` (**fail-closed**). When unlinked/unenrolled, it honestly reports **word-only mode**. Only opens Android's `KeyguardManager.requestDismissKeyguard`; never stores or auto-types PINs/passwords. App locks stay manual. |
| **Gemma download stuck at `"Waiting for Wi-Fi (0%)"` even on Wi-Fi** | Fixed | Added **`Download now (any network)`** in `PhoneSetup.tsx` backed by a direct HTTPS streaming downloader in `BrainPlugin.kt` (HTTPS-only redirects, live `%`, cancel support, pinned SHA-256 verification) to bypass Android `DownloadManager`'s metered Wi-Fi pause/stall. Also shows real `DownloadManager` reason codes, keeps the button visible even while stuck in `waiting`, shows live download progress on the **AI and keys → Gemma on this phone** row, and explains where to reopen Gemma after closing setup. |
| **GitHub ID & links** | Updated | Updated source/issues/releases/credits links to `idk03-max` and `idk03-max/OpenUltron-tweaks` in `BrainPlugin.kt`, `brain.ts`, `PhoneSettings.tsx`, and `UltronPage.tsx` (replacing `@mrashwathama on Instagram` while keeping upstream credit *"based on OpenUltron by Nitish"* and valid upstream privacy/credits links). |

---

## 2. Verification Results (Latest Runs)

| Check | Result |
| --- | --- |
| Python syntax & pytest (`test_ultron_tweaks.py`, `test_language_packs.py`, `test_desktop_language.py`) | **33 passed** (unchanged Python files) |
| TypeScript `npx tsc -b --noEmit` | **0 errors** |
| Frontend Vitest `npx vitest run` | **64/64 files, 659/659 tests passed** |
| Frontend Tauri bundle `npm run build:tauri` | **Passed** (`dist/` built, 41 precached entries) |
| Android APK build (`aarch64` debug, clean `arm64-v8a` only) | **Passed** (zero Kotlin/Rust errors; only pre-existing deprecation warnings) |
| Android JVM unit tests (`:app:testUniversalDebugUnitTest`) | **36/36 passed** (0 failures, 0 errors, 0 skipped; `PilotRulesTest`: 16/16) |
| Slim `arm64` APK (`llvm-strip` + `zipalign -f -p 4` + `apksigner`) | **47 MB, V3.0 signed & verified** |
| Patch cleanliness (`git apply --check` on clean `b17508f`) | **Passed** (18 files, 76 KB) |

---

## 3. Install & Build Instructions

### Android
- Uninstall the official OpenUltron APK first, then install `OpenUltron-tweaks-arm64-debug.apk`.
- If **Gemma on this phone** ever stalls on Wi-Fi, tap **`Download now (any network)`** (keep the app open during the direct download). You can always reopen Gemma via **Settings → AI and keys → Gemma on this phone**.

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

For Telugu speech input on PC, add to `C:\Users\<you>\.openjarvis\cloud-keys.env`:

```env
ULTRON_STT_LANGUAGE=te
ULTRON_DESKTOP_STT=small
```

Optional PC env flags:
- `ULTRON_SHOW_CURSOR=1` — re-enable the red Pilot cursor overlay on Windows.
- `ULTRON_TELUGU_VOICE=te-IN-ShrutiNeural` — override the default `te-IN-MohanNeural` Edge TTS voice.
