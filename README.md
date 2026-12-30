## Direct Download (Phone — arm64-v8a)

- **File in this repo & `v1.0.0-tweaks` Release Assets:** `OpenUltron-tweaks-arm64-debug.apk` (46.3 MB, `48,531,556` bytes, stripped debug symbols from `libultron_phone_lib.so`, zipaligned, V3.0 debug-signed)
- **SHA-256:** `00d6197d7a318639dd3d762d81893bc09f711448c53de1ec313b0666de944d46`
- **Signing cert SHA-256:** `b0e21b31dafef6589c47d74a7d5a5a9278a3f379d522746ecc00c53b022fcbce` (same debug keystore as the previous `OpenUltron-tweaks-arm64-debug.apk`, so you can install directly over it; uninstall the official upstream OpenUltron app first if switching from it).

---

# OpenUltron Custom Tweaks — Status, Patch & Setup Guide

- **Custom repo / GitHub ID:** `https://github.com/idk03-max/OpenUltron-tweaks` (`idk03-max`)
- **Upstream repository:** `https://github.com/codeWithNitish01/OpenUltron`
- **Base commit:** `b17508f` (`b17508f0b3a995313b14b2f9684f09e6c69dfcac`)
- **Patch file:** `ultron-tweaks.patch` (21 files, 100 KB, verified with `git apply --check` on a clean `b17508f` archive)
  - SHA-256: `aeb0934360338708fde5f001ace465d87471dc3ef7789eb105bae823363957df`

---

## 1. What Is Included

| Request / Issue | Status | What changed / notes |
| --- | --- | --- |
| Target both **PC and Android** | Done | Updated frontend (`frontend/src`), PC Python (`src/ultron`), and Android Kotlin (`android/src-tauri/gen/android/...`). |
| Keep assistant name & wake word as **Ultron** | Done | Unchanged everywhere. |
| **Gemini Helium, Hydrogen & all active Gemini chat models + thinking levels** | Done | Added **Settings → AI and keys → Gemini models** (`PhoneSettings.tsx`, `brain.ts`, `phone.ts`) with **Auto** (`gemini-3.5-flash-lite` → `gemini-helium` → `gemini-4-hydrogen` → `gemini-3.8-flash`, Pilot starting with `gemini-helium` → `gemini-4-hydrogen`) plus 11 verified active chat/multimodal models: **Free & Paid tiers** (`gemini-helium`, `gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3-flash-preview`, `gemini-2.5-flash-lite`) and **Paid API tier only** (`gemini-4-neon`, `gemini-4-carbon`, `gemini-3.1-pro-preview`). Added thinking selector (`Minimal`, `Low`, `Medium`, `High`, `Extra (xhigh)` on Helium/Hydrogen/Neon, `Off` on 2.5 Flash-Lite) with per-model clamping, automatic `max_tokens` scaling (`2000`–`65536`), silent-thinking timeout scaling (`20s` / `60s` / `120s`), Pilot cap at `medium`, and fast free-tier default key validation in `tryKey()`. Live-only audio, image, video, music, embedding, and deprecated models (`gemini-4-argon`, `gemini-2.5-pro`, `gemini-2.5-flash`) are excluded. |
| **Native Telugu + English** (everyday Telangana / Andhra style) | Done (with caveat below) | Added `te-IN` (**Telugu + English**) in both desktop Settings (`UltronPage.tsx`) and Android Settings (`PhoneSettings.tsx`), natural Telangana/Andhra system prompt rules + Tenglish detection (`frontend/src/lib/language.ts`), Telugu Unicode speech filtering, browser/Android `te-IN` TTS routing, and PC Edge TTS Telugu voice (`te-IN-MohanNeural`, override via `ULTRON_TELUGU_VOICE`) in `src/ultron/ultron_voice.py`. Select **Telugu + English** in **Settings → Voice and language → Language you speak** so Android's recognizer switches from `en-IN` to `te-IN`. `src/ultron/languages/te.json` was intentionally left out until a native Telugu speaker reviews every action phrase (`yes`, `no`, `remember`, `forget`, `remind`). |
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
| Frontend Vitest `npx vitest run` | **64/64 files, 664/664 tests passed** |
| Frontend Tauri bundle `npm run build:tauri` | **Passed** (`dist/` built, 41 precached entries, bundle `index-CRve5Jj8.js` confirmed inside stripped `libultron_phone_lib.so`) |
| Android APK build (`aarch64` debug, clean `arm64-v8a` only) | **Passed** (zero Kotlin/Rust errors; only pre-existing deprecation warnings) |
| Android JVM unit tests (`:app:testUniversalDebugUnitTest`) | **36/36 passed** (0 failures, 0 errors, 0 skipped) |
| Slim `arm64` APK (`llvm-strip` + `zipalign -f -p 4` + `apksigner`) | **46.3 MB, V2 + V3.0 signed & verified** |
| Patch cleanliness (`git apply --check` on clean `b17508f`) | **Passed** (21 files, 100 KB, 1263 insertions / 68 deletions) |

---

## 3. Install & Build Instructions

### Android
- Install `OpenUltron-tweaks-arm64-debug.apk` right over the previous tweaks build (or uninstall official OpenUltron first if switching).
- For Telugu speech input, go to **Settings → Voice and language → Language you speak → Telugu + English**.
- To talk freely without saying `"Ultron"` first, turn OFF **Settings → Voice and language → Say "Ultron" to start**.
- To choose **Gemini Helium**, **Gemini 4 Hydrogen**, or thinking level (`Extra (xhigh)`), go to **Settings → AI and keys → Gemini models**.
- If **Gemma on this phone** ever stalls on Wi-Fi, tap **`Download now (any network)`** (keep the app open during the direct download).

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
