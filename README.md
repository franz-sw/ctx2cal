# ContextToCalendar

Turn pasted text into a ready-to-share calendar event — entirely on-device. No cloud upload, no account, no calendar permission needed.

<!-- GitHub About / project description (copy-paste for the top-right corner):
     Paste any text and turn it into a calendar event — 100% on-device (Gemini Nano / LiteRT-LM), private by design, no cloud or account.
-->

## For users — what it does

ContextToCalendar takes **one block of text** (a message, an email excerpt, a screenshot caption, anything) and turns it into **one editable calendar-event draft**: title, start, end, all-day flag, location and description.

**How it works**

1. **Paste** text that describes one event (e.g. "Dentist appointment next Tuesday at 14:30 at Main St Clinic"). You can paste from the clipboard, type it, or share text into the app from other apps.
2. **Extract** — the on-device model reads the text and fills the draft for you. If only part of the event is in the text, the rest is left empty for you to complete.
3. **Review & edit** the draft in place (date/time pickers, all-day toggle, location, description).
4. **Save it your way**:
   - **Share to calendar** — opens your calendar app's insert screen (`ACTION_INSERT`), you pick the calendar, nothing is written without you confirming.
   - **Download .ics** — saves a standard RFC 5545 calendar file to Downloads that you can import into any calendar app.

**Private by design**

- Extraction runs **100% on your device** (Gemini Nano via AICore, or a downloaded LiteRT-LM model). Your text never leaves the phone.
- No account, no telemetry of your pasted text, no cloud LLM calls.
- Sharing to calendar needs no calendar permission — the calendar app does the writing after your confirmation.

**Which devices work (v1)**

- **Android (supported):**
  - **Gemini Nano (ML Kit GenAI / AICore)** — supported Android devices with AICore; used by default when available.
  - **LiteRT-LM (`.litertlm`)** — 64-bit Android (`arm64-v8a` / `x86_64`) with enough RAM/storage; GPU acceleration when supported, automatic CPU fallback on older GPUs.
- **iOS (not supported in v1)** — the app degrades cleanly to an "unsupported" state.

**First-time setup**

If no model is ready, open **Setup** (top-right). The app checks your device (RAM, storage, ABI, GPU) and recommends a model. Download it **once** (Wi-Fi recommended) and extraction works fully offline afterwards. You can keep several models, switch between them and Gemini Nano, test prompts in the playground, and delete models again.

| Model | Approx. size | Min RAM | Good for |
|---|---|---|---|
| Qwen3 0.6B INT4 | ~343 MB | 4 GB | Smallest & fastest |
| Qwen3 1.7B INT4 | ~977 MB | 6 GB | Balanced quality & size |
| Gemma 4 E2B | ~2.59 GB | 8 GB | High quality |
| Gemma 4 E4B | ~3.66 GB | 12 GB | Highest accuracy |

Models are labeled **Recommended**, **CPU only · may be slow**, or **Incompatible** (download disabled when RAM/storage/ABI requirements are not met).

**Good to know**

- One paste = one event. If the text contains several dates, the first/main event wins.
- Relative dates ("next Tuesday", "tomorrow") are resolved against today and your timezone.
- No event in the text? You get a clear "No event found" notice instead of a wrong draft.

---

## For developers — build, run & contribute

Kotlin Multiplatform + Compose Multiplatform on **Amper** (JetBrains). Package: `de.franzsw.ctx2cal`.

> This is **not** a Gradle project — there is no `build.gradle` / `settings.gradle`. Builds go through the Amper CLI in the repo root.

### Layout

| Path | What it is |
|---|---|
| `project.yaml` | Amper project manifest (lists modules) |
| `shared/` | `kmp/lib` — Compose UI (`App.kt`, `Platform.kt` expect/actual) |
| `androidApp/` | `android/app` — `MainActivity` hosting `shared.App()`; namespace `de.franzsw.ctx2cal` |
| `iosApp/` | `ios/app` — Compose + Swift, `ViewController` |
| `libs.versions.toml` | Version catalog |
| `opencode.jsonc` + `AGENTS.md` | OpenCode V2 project config + agent instructions |
| `openspec/` | OpenSpec specs / changes |

### Stack

- **KMP + Compose Multiplatform** — `shared/` stays platform-agnostic; platform APIs only in `shared/src@android/` / `shared/src@ios/`.
- **Navigation 3** (`NavDisplay` + type-safe `NavKey`s) — routes in `shared/src/core/navigation/Routes.kt`: `ExtractRoute`, `ModelSetup`, `ModelTest(modelId, modelName)`.
- **Koin** (`koin-compose` / `koin-compose-viewmodel` / `koin-compose-navigation3`) — shared `appModule` wires ViewModels; `platformModule` supplies ports per platform.
- **On-device LLMs (Android only)** — ML Kit GenAI (`genai-prompt`) for Gemini Nano + LiteRT-LM (`litertlm-android`) for downloadable `.litertlm` models.
- **kotlinx-serialization-json / coroutines / lifecycle-viewmodel-compose**.

### Architecture

- **Entry:** `shared/src/App.kt` — `AppTheme` + `KoinApplication(appModule, platformModule)` + `Scaffold` + `NavDisplay`. Screens: Extract (`shared/src/extract/presentation/`), Model Setup (`shared/src/setup/presentation/`), Model Test playground (`shared/src/test_playground/presentation/`).
- **Ports (hexagonal):** `shared/src/core/domain/ports/Ports.kt` — `EventExtractor`, `ModelCatalog`, `ModelDownloader`, `DeviceCapabilitiesProvider`, `CalendarSharer`, `IcsExporter`, `ModelTester`, `SettingsRepository`. Android implements them in `shared/src@android/core/data/...`; iOS provides unsupported stubs in `shared/src@ios/core/platform/IosUnsupportedPorts.kt`.
- **Routing:** `ExtractorRouter` (`shared/src/core/domain/routing/ExtractorRouter.kt`) routes to the active selection (Nano or a specific downloaded LiteRT model) and falls back to the other ready backend if the primary fails at runtime.
- **Extraction contract:** `EventJsonParser` (`shared/src/extract/domain/EventJsonParser.kt`) builds the system/user prompt (`Today is … in timezone …`, ≤ 2000 input chars) and strictly validates the model's JSON — one retry, then fail. Expected shape: `{"title": "...", "start": "2026-11-25T10:00:00", "end": "...", "description": "...", "location": "..."}` or `{"noEvent": true}`. Malformed/truncated output is salvaged field-by-field; the raw model output is kept for diagnostics.
- **Domain model:** `CalendarEventDraft` (`shared/src/core/domain/model/CalendarEventDraft.kt`) — ISO-8601 validation, range checks and pure-Kotlin `IsoDateTime` math (no kotlinx-datetime). End date for all-day events is the inclusive last day; ICS export converts it to the RFC 5545 exclusive `DTEND` (`end + 1 day`).
- **ICS export:** `IcsBuilder` (`shared/src/core/data/ics/IcsBuilder.kt`) — RFC 5545 escaping, CRLF, 75-char line folding, UID/DTSTAMP. Android writes via MediaStore to Downloads (`AndroidIcsExporter`).
- **Downloads & suitability:** `ModelCatalogEntries` (`shared/src/core/domain/model/ModelCatalogModels.kt`) — curated **Apache-2.0 ungated** catalog on `litert-community`. Models download via `DownloadManager` to `filesDir/models/<id>.litertlm`. `ModelSuitabilityEvaluator` checks ABI, total RAM, free internal/external storage, Android SDK, SoC and GLES/Vulkan GPU signals → `Recommended` / `CpuOnlySlow` / `Incompatible`.
- **Bounded inference:** LiteRT-LM runs through `Conversation` with model chat templates, disabled thinking tokens, deterministic sampling, capped input/context/output budgets, finite per-attempt timeouts and native `cancelProcess()` on timeout or cancellation.
- **Settings:** `SettingsRepository` persists the active model id and the editable system prompt (resettable to the `EventJsonParser` default).

### Why no Koog?

Koog is a general-purpose LLM framework: it has **no ML Kit GenAI client** (Gemini Nano), its LiteRT-LM client is beta-grade, and its abstraction level is wrong for single-shot structured extraction. v1 needs exactly one thing — one JSON event per paste, on-device — so the app talks to ML Kit/LiteRT directly behind a single `EventExtractor` port and validates the JSON strictly. A Koog adapter could be added behind that port later if a second provider appears.

### Run / Build / Test

Windows (PowerShell/CMD):

```bat
kotlin.bat --help
kotlin.bat check
kotlin.bat build
kotlin.bat test
```

macOS/Linux: `./kotlin --help`, `./kotlin check`, `./kotlin build`, `./kotlin test`.

Open in Android Studio as an Amper project (not a Gradle sync). Unit tests live in `shared/test/`, `shared/test@android/`, `shared/test@ios/` (`EventJsonParserTest`, `IcsBuilderTest`, `CalendarEventDraftTest`, `ExtractorRouterTest`, `ModelSetupViewModelTest`, …).

### Contributing rules

- Do not add Gradle files or convert to Gradle without an explicit request.
- Edit `module.yaml` / `libs.versions.toml` for dependencies, never generated `build/` output.
- Keep `shared/src/` platform-agnostic; platform APIs only in `src@android/` / `src@ios/`.
- Verify with the CLI, e.g. `.\kotlin.bat check` / `.\kotlin.bat test --all` (or `.\kotlin.bat build`) as applicable.

### OpenCode / agents

Project config lives in `opencode.jsonc` (schema `https://opencode.ai/config.json`) with instructions from `AGENTS.md`. Config reloads automatically on save; use `/reload` to force a full reload. Do **not** restart OpenCode after config edits.
