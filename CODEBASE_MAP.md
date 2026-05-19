# Dicio Android — Codebase Map & Orientation Guide

## High-Level Architecture

Dicio is a **multilingual, offline-capable, open-source voice assistant for Android**. It is built with Kotlin, Jetpack Compose, Hilt (Dagger), and a custom sentence-matching engine. The project is a **multi-module Gradle build**.

```mermaid
graph TD
    subgraph "Gradle Modules"
        APP["<b>:app</b><br>Android application<br>Skills, UI, IO, DI"]
        SKILL["<b>:skill</b><br>Skill SDK library<br>Base classes & standard recognizer"]
        SCP["<b>sentences-compiler-plugin</b><br>Gradle plugin<br>YAML → Kotlin codegen"]
        UCP["<b>unicode-cldr-plugin</b><br>Gradle plugin<br>Language names from CLDR"]
    end

    APP --> SKILL
    APP --> SCP
    APP --> UCP

    style APP fill:#4a90d9,color:#fff
    style SKILL fill:#7b68ee,color:#fff
    style SCP fill:#e67e22,color:#fff
    style UCP fill:#27ae60,color:#fff
```

---

## Module Breakdown

### 1. `:skill` — The Skill SDK  
**Path:** [skill/src/main/java/org/dicio/skill/](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/)

This is a **standalone library** that defines the abstract contracts every skill must implement. It has **zero dependency** on the `:app` module, meaning skills are defined against a clean API.

| File | Purpose |
|---|---|
| [Skill.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/Skill.kt) | **The central abstract class.** Generic on `<InputData>`. Two abstract methods: `score()` → scores user input and extracts data; `generateOutput()` → produces a `SkillOutput`. |
| [SkillInfo.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/SkillInfo.kt) | **Metadata & factory.** Provides `id`, `name()`, `sentenceExample()`, `icon()`, `neededPermissions`, `renderSettings`, and the crucial `build(ctx)` factory method. |
| [SkillOutput.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/SkillOutput.kt) | **Output contract.** `getSpeechOutput()` → spoken text; `GraphicalOutput()` → Compose UI; `getInteractionPlan()` → controls conversation flow. |
| [Score.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/Score.kt) | Score interface + `AlwaysBestScore`, `AlwaysWorstScore`, `FloatScore` implementations. |
| [Specificity.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/Specificity.kt) | `HIGH`, `MEDIUM`, `LOW` — determines priority tiers in ranking. |
| [InteractionPlan.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/InteractionPlan.kt) | Sealed interface controlling multi-turn conversations: `FinishInteraction`, `Continue`, `StartSubInteraction`, `ReplaceSubInteraction`, `FinishSubInteraction`. |
| [Permission.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/skill/Permission.kt) | `NormalPermission` and `SecurePermission` types for runtime permission requests. |
| [SkillContext.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/context/SkillContext.kt) | Interface providing `android` (Context), `locale`, `sentencesLanguage`, `parserFormatter`, `speechOutputDevice`, `previousOutput`, `standardMatchHelper`. |
| [SpeechOutputDevice.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/context/SpeechOutputDevice.kt) | Interface: `speak()`, `stopSpeaking()`, `isSpeaking`, `runWhenFinishedSpeaking()`. |

**Standard Recognizer sub-package** (`skill/standard/`):

| File | Purpose |
|---|---|
| [StandardRecognizerSkill.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/standard/StandardRecognizerSkill.kt) | Extends `Skill<T>`, delegates `score()` to a `StandardRecognizerData<T>`. Most skills extend this. |
| [StandardRecognizerData.kt](file:///home/andrew/Projects/Code/android/dicio-android/skill/src/main/java/org/dicio/skill/standard/StandardRecognizerData.kt) | Holds compiled sentence patterns per language. Tries each pattern, returns the best-scoring match. **Auto-generated** by the sentences compiler plugin. |
| `construct/` | The internal matching engine: `WordConstruct`, `CapturingConstruct`, `CompositeConstruct`, `OrConstruct`, `OptionalConstruct`, `NumberConstruct`, `DurationConstruct`, `DateTimeConstruct`, etc. |

---

### 2. `sentences-compiler-plugin` — YAML → Kotlin Code Generation  
**Path:** [sentences-compiler-plugin/](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/)

A **Gradle plugin** that runs at build time to transform YAML sentence definitions into Kotlin source code.

```mermaid
flowchart LR
    A["skill_definitions.yml<br><i>Defines skills, sentence IDs,<br>captures, specificity</i>"] --> B["sentences-compiler-plugin"]
    C["en/weather.yml<br>it/weather.yml<br>de/weather.yml<br>..."] --> B
    B --> D["<b>Sentences.kt</b><br>(generated)<br>Sentences.Weather<br>Sentences.Open<br>..."]
```

**Key files:**

| File | Purpose |
|---|---|
| [SentencesCompilerPlugin.kt](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/src/main/kotlin/org/stypox/dicio/sentencesCompilerPlugin/SentencesCompilerPlugin.kt) | Registers the Gradle task, adds generated source to sourcesets. |
| [SentencesCompilerTask.kt](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/src/main/kotlin/org/stypox/dicio/sentencesCompilerPlugin/SentencesCompilerTask.kt) | Reads `src/main/sentences/`, calls extract → parse → check → generate. |
| [SkillDefinitionsFile.kt](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/src/main/kotlin/org/stypox/dicio/sentencesCompilerPlugin/data/SkillDefinitionsFile.kt) | Data model for `skill_definitions.yml`: skill ID, specificity, sentence IDs, capture types (`string`, `number`, `duration`, `date_time`). |
| [ExtractDataFromFiles.kt](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/src/main/kotlin/org/stypox/dicio/sentencesCompilerPlugin/data/ExtractDataFromFiles.kt) | Reads each `<lang>/<skill_id>.yml` file, validates sentence IDs match definitions. |
| [GenerateSkillSentencesKt.kt](file:///home/andrew/Projects/Code/android/dicio-android/sentences-compiler-plugin/src/main/kotlin/org/stypox/dicio/sentencesCompilerPlugin/gen/GenerateSkillSentencesKt.kt) | Generates `Sentences.kt` using KotlinPoet. Each skill gets a sealed interface + data classes per sentence + `languageToData` map + `operator fun get(language)`. |

**Input:** [skill_definitions.yml](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/sentences/skill_definitions.yml) + per-language YAML files in [app/src/main/sentences/](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/sentences/)

**Output:** `app/build/generated/sentences_compiler_plugin/org/stypox/dicio/sentences/Sentences.kt`

---

### 3. `:app` — The Android Application  
**Path:** [app/src/main/kotlin/org/stypox/dicio/](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/)

This is where all the concrete skills, UI, IO, evaluation engine, and DI live.

---

## The Skill Lifecycle (End to End)

```mermaid
sequenceDiagram
    participant User
    participant STT as STT Input Device
    participant Eval as SkillEvaluator
    participant Ranker as SkillRanker
    participant Skill as Winning Skill
    participant TTS as Speech Output
    participant UI as Compose UI

    User->>STT: Speaks "What's the weather in Rome?"
    STT->>Eval: InputEvent.Final(utterances)
    Eval->>Ranker: getBest(ctx, input) for each utterance
    Ranker->>Ranker: Score all skills by specificity tiers
    Ranker-->>Eval: SkillWithResult (WeatherSkill, score=0.95, inputData)
    Eval->>Skill: generateOutput(ctx, inputData)
    Skill-->>Eval: WeatherOutput.Success(...)
    Eval->>TTS: speak(speechOutput)
    Eval->>UI: Add to InteractionLog state
    UI->>UI: Render GraphicalOutput()
```

---

## Evaluation Engine (`app/eval/`)

| File | Purpose |
|---|---|
| [SkillHandler.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/eval/SkillHandler.kt) | **Skill registry.** Contains `allSkillInfoList` — the hardcoded list of all skill `Info` objects. Watches locale + enabled-skills settings to rebuild the `SkillRanker`. |
| [SkillRanker.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/eval/SkillRanker.kt) | **Ranking algorithm.** Groups skills into HIGH/MEDIUM/LOW specificity buckets. Uses a 3-round threshold system to pick the best skill. Manages a **stack of skill batches** for multi-turn conversations. |
| [SkillEvaluator.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/eval/SkillEvaluator.kt) | **Orchestrator.** Receives `InputEvent`s, calls the ranker, handles permissions, runs `generateOutput()`, processes the `InteractionPlan`, manages TTS, and updates `InteractionLog` state. |
| [SkillWithResult.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/eval/SkillWithResult.kt) | Wraps a Skill + its score + extracted inputData for deferred output generation. |

### Ranking Thresholds

| Round | HIGH | MEDIUM | LOW |
|---|---|---|---|
| 1st | > 0.85 | — | — |
| 2nd | > 0.80 | > 0.90 | — |
| 3rd | > 0.70 | > 0.80 | > 0.90 |

If nothing passes, the **fallback skill** (TextFallback) is used.

---

## Existing Skills

All skills live in [app/src/main/kotlin/org/stypox/dicio/skills/](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/skills/). Each skill follows the **3-file pattern**:

| Skill | ID | Specificity | Files | Description |
|---|---|---|---|---|
| **Weather** | `weather` | HIGH | `WeatherInfo`, `WeatherSkill`, `WeatherOutput` | Calls OpenWeatherMap API, shows temperature/wind/icon |
| **Search** | `search` | LOW | `SearchInfo`, `SearchSkill`, `SearchOutput` | Scrapes DuckDuckGo HTML results |
| **Lyrics** | `lyrics` | HIGH | `LyricsInfo`, `LyricsSkill`, `LyricsOutput` | Song lyrics lookup |
| **Open** | `open` | MEDIUM | `OpenInfo`, `OpenSkill`, `OpenOutput` | Launch installed apps by name |
| **Calculator** | `calculator` | MEDIUM | `CalculatorInfo`, `CalculatorSkill`, `CalculatorOutput` | Math expressions via exp4j |
| **Navigation** | `navigation` | HIGH | `NavigationInfo`, `NavigationSkill`, `NavigationOutput` | Opens map intent for directions |
| **Telephone** | `telephone` | LOW | `TelephoneInfo`, `TelephoneSkill`, `TelephoneOutput` + `ConfirmCallOutput`, `ContactChooserName`, `ContactChooserIndex` | Multi-turn contact calling with confirmation |
| **Timer** | `timer` | HIGH | `TimerInfo`, `TimerSkill`, `TimerOutput`, `SetTimer` | Set/cancel/query timers |
| **Current Time** | `current_time` | HIGH | `CurrentTimeInfo`, `CurrentTimeSkill`, `CurrentTimeOutput` | Tells the time |
| **Media** | `media` | HIGH | `MediaInfo`, `MediaSkill`, `MediaOutput`, `MediaNotificationListener` | Play/pause/next/previous media |
| **Joke** | `joke` | HIGH | `JokeInfo`, `JokeSkill`, `JokeOutput` | Fetches a joke |
| **Listening** | `listening` | HIGH | `ListeningInfo`, `ListeningSkill`, `ListeningOutput` | Start/stop wake word service |
| **Translation** | `translation` | HIGH | `TranslationInfo`, `TranslationSkill`, `TranslationOutput` | Translate text between languages |
| **Notify** | `notify` | HIGH | `NotifyInfo`, `NotifySkill`, `NotifyOutput`, `NotifyHandler` | Read active notifications |
| **Flashlight** | `flashlight` | HIGH | `FlashlightInfo`, `FlashlightSkill`, `FlashlightOutput` | Turn flashlight on/off |
| **TextFallback** | `text` | — | `TextFallbackInfo`, `TextFallbackSkill`, `TextFallbackOutput` | Fallback when nothing matches |

---

## Sentence Definitions (YAML)

### `skill_definitions.yml`

Defines the **schema** for each skill's sentences:

```yaml
- id: weather          # matches the YAML filename
  specificity: high    # HIGH, MEDIUM, LOW
  sentences:
    - id: current      # sentence variant ID
      captures:
        - id: where    # named capture group
          type: string # string | number | duration | date_time
```

### Per-language YAML (e.g. `en/weather.yml`)

```yaml
current:
  - (what|how is|s)|whats the weather like? (in|on .where.)?
  - weather (in|on? .where.)?
```

**Sentence syntax:**

| Syntax | Meaning |
|---|---|
| `word` | Literal word (match required) |
| `word1\|word2` | Alternatives (OR) |
| `word?` | Optional word |
| `(group)` | Grouping |
| `.captureName.` | Named capturing group (dot-delimited) |
| `<s?>` | Optional suffix — e.g. `notification<s?>` matches "notification" or "notifications" |

---

## IO Subsystem

### Input (`io/input/`)

| Component | Path | Purpose |
|---|---|---|
| `SttInputDevice` | [SttInputDevice.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/io/input/SttInputDevice.kt) | Base STT input device |
| `VoskInputDevice` | `io/input/vosk/` | Offline speech recognition using Vosk |
| `ExternalPopupInputDevice` | `io/input/external_popup/` | Delegates to external STT apps |
| `SttService` | `io/input/stt_service/` | Android RecognitionService implementation |
| `SttPopup` | `io/input/stt_popup/` | Speech popup UI |
| `InputEvent` | [InputEvent.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/io/input/InputEvent.kt) | Sealed class: `None`, `Partial`, `Final`, `Error` |

### Speech Output (`io/speech/`)

| Implementation | Purpose |
|---|---|
| `AndroidTtsSpeechDevice` | Android TTS engine |
| `ToastSpeechDevice` | Shows a Toast |
| `SnackbarSpeechDevice` | Shows a Snackbar |
| `NothingSpeechDevice` | No-op |
| `InstantSpeechDevice` | For tests |

### Wake Word (`io/wake/`)

| Component | Purpose |
|---|---|
| `WakeService` | Foreground service that listens for "Hey Dicio" |
| `OpenWakeWordDevice` | OWW model for wake word detection |
| `BootBroadcastReceiver` | Starts wake service on boot |

### Graphical Output Helpers (`io/graphical/`)

| Component | Purpose |
|---|---|
| `Headline`, `Subtitle`, `Body` | Reusable Compose text components |
| `HeadlineSpeechSkillOutput` | `SkillOutput` where graphical = speech headline |
| `ErrorSkillOutput` | Error display |
| `MissingPermissionsSkillOutput` | Permission-denied display |

---

## Dependency Injection (Hilt)

**Path:** [app/src/main/kotlin/org/stypox/dicio/di/](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/di/)

| File | Purpose |
|---|---|
| `SkillContextImpl` | Implements `SkillContext` interface, injected as singleton |
| `SkillContextInternal` | Extended interface with mutable fields for eval engine |
| `SkillContextModule` | Hilt module providing `SkillContext` |
| `SpeechOutputDeviceWrapper` | Wraps speech output, switchable by user settings |
| `SttInputDeviceWrapper` | Wraps STT input, switchable by user settings |
| `WakeDeviceWrapper` | Wraps wake word device |
| `LocaleManager` | Manages locale state from settings + system |
| `NetworkModule` | OkHttp client provider |

---

## UI Layer (Jetpack Compose)

**Path:** `app/src/main/kotlin/org/stypox/dicio/ui/`

| Directory | Purpose |
|---|---|
| `ui/home/` | Main screen: `HomeScreen`, `HomeScreenViewModel`, `InteractionComponents`, `InteractionData`, `SttButton`, `WakeWordWidget`, `WhatICanDo` |
| `ui/theme/` | Material 3 theming: `Theme.kt`, `Type.kt` |
| `ui/settings/` | Settings screens |

**Key data structures** in [InteractionData.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/ui/home/InteractionData.kt):
- `InteractionLog` — full conversation history
- `Interaction` — a single conversation with a skill
- `QuestionAnswer` — one user input + one skill output
- `PendingQuestion` — currently being processed

---

## Settings & Protobuf

- User settings stored via **DataStore + Protobuf** (`UserSettings` proto)
- Skill-specific settings (e.g. Weather) also use DataStore
- Enabled/disabled skills tracked in `UserSettings.enabledSkillsMap`

---

## Utility Classes

| File | Purpose |
|---|---|
| [RecognizeYesNoSkill.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/util/RecognizeYesNoSkill.kt) | Reusable skill that scores yes/no against `UtilYesNo` sentences |
| [RecognizeEverythingSkill.kt](file:///home/andrew/Projects/Code/android/dicio-android/app/src/main/kotlin/org/stypox/dicio/util/RecognizeEverythingSkill.kt) | Skill that matches any input with `AlwaysBestScore` |
| `ConnectionUtils.kt` | HTTP GET + JSON parsing helpers |
| `StringUtils.kt` | String distance calculations for fuzzy matching |
| `PermissionUtils.kt` | Permission constant definitions |

---

## Build & External Dependencies

- **Hilt** for DI
- **Jetpack Compose** for UI
- **Protobuf + DataStore** for settings persistence
- **Vosk** for offline speech recognition
- **LiteRT (TF Lite)** for OpenWakeWord
- **exp4j** for calculator
- **Jsoup** for HTML scraping (search)
- **Coil** for image loading
- **dicio-numbers** (git submodule) for number/duration parsing
- **dicio-sentences-compiler** (git submodule) for sentence compiler library
