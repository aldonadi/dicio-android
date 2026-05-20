# How To Add a Skill to Dicio

This guide walks through every step required to add a brand-new skill to the Dicio voice assistant. We'll use a concrete example: a **"Create TODO"** skill that listens for something like *"Hey Dicio, create a Microsoft TODO item"*, collects the note text from the user in a follow-up turn, and then fires an Android intent to the TODO app.

> **Prerequisite knowledge:** Kotlin, basic Android development, Jetpack Compose.

---

## Table of Contents

1. [Overview of the Pieces](#1-overview-of-the-pieces)
2. [Step 1: Define the Skill in `skill_definitions.yml`](#step-1-define-the-skill-in-skill_definitionsyml)
3. [Step 2: Create Sentence YAML Files (per language)](#step-2-create-sentence-yaml-files-per-language)
4. [Step 3: Create the Kotlin Skill Package](#step-3-create-the-kotlin-skill-package)
   - [3a. `TodoInfo.kt` — SkillInfo (metadata + factory)](#3a-todoinfoktskillinfomdashmetadata--factory)
   - [3b. `TodoSkill.kt` — Skill (scoring + output generation)](#3b-todoskillktskillyaml-scoring--output-generation)
   - [3c. `TodoOutput.kt` — SkillOutput (speech + UI + interaction plan)](#3c-todooutputktskilloutputmdashspeech--ui--interaction-plan)
   - [3d. `TodoCollectNoteSkill.kt` — Follow-up Skill (multi-turn)](#3d-todocollectnoteskillktmdashfollow-up-skill-multi-turn)
5. [Step 4: Register the Skill in `SkillHandler`](#step-4-register-the-skill-in-skillhandler)
6. [Step 5: Add String Resources](#step-5-add-string-resources)
7. [Step 6: Build & Verify](#step-6-build--verify)
8. [Appendix A: Sentence Syntax Reference](#appendix-a-sentence-syntax-reference)
9. [Appendix B: InteractionPlan Options](#appendix-b-interactionplan-options)
10. [Appendix C: Permissions](#appendix-c-permissions)
11. [Appendix D: Discovering & Sending Intents to External Apps](#appendix-d-discovering--sending-intents-to-external-apps)

---

## 1. Overview of the Pieces

Adding a skill touches these parts of the codebase:

```
app/src/main/sentences/
├── skill_definitions.yml          ← (1) Declare skill + sentence schema
├── en/
│   └── todo.yml                   ← (2) English sentence patterns
├── it/
│   └── todo.yml                   ← (2) Italian sentence patterns (optional)
└── ...

app/src/main/kotlin/org/stypox/dicio/skills/todo/
├── TodoInfo.kt                    ← (3a) SkillInfo: metadata, icon, factory
├── TodoSkill.kt                   ← (3b) Skill: scoring + output generation
├── TodoOutput.kt                  ← (3c) SkillOutput: speech, UI, interaction plan
└── TodoCollectNoteSkill.kt        ← (3d) Follow-up skill for multi-turn

app/src/main/kotlin/org/stypox/dicio/eval/
└── SkillHandler.kt                ← (4) Register in allSkillInfoList

app/src/main/res/values/
└── strings.xml                    ← (5) String resources
```

The build system takes care of the rest:
- The **`sentences-compiler-plugin`** reads `skill_definitions.yml` + the per-language YAML files and **generates** `Sentences.kt` at build time, producing a `Sentences.Todo` sealed interface with data classes for each sentence variant.
- The **`SkillHandler`** iterates `allSkillInfoList`, calls `build(ctx)` on each, and feeds the resulting `Skill` instances to the `SkillRanker`.
- The **`SkillEvaluator`** runs the ranking algorithm, calls `generateOutput()` on the winner, and processes its `InteractionPlan` for multi-turn flows.

---

## Step 1: Define the Skill in `skill_definitions.yml`

**File:** `app/src/main/sentences/skill_definitions.yml`

Add a new entry to the `skills` list:

```yaml
  - id: todo
    specificity: high
    sentences:
      - id: create
        captures:
          - id: note_text
            type: string
```

### What each field means

| Field | Description |
|---|---|
| `id` | Unique ID. Must match the YAML filename in each language folder (e.g. `en/todo.yml`). |
| `specificity` | `high`, `medium`, or `low`. High-specificity skills win ties against lower ones. Use `high` when your trigger phrases are very specific. |
| `sentences[].id` | Identifies a sentence variant. The code generator creates a data class for each. |
| `sentences[].captures[]` | Named capturing groups that extract data from the user's utterance. |
| `captures[].type` | `string` (raw text), `number` (parsed number), `duration` (parsed duration), `date_time` (parsed date/time). |

> **Note:** If your skill has no captures (e.g. "tell me a joke"), omit the `captures` field entirely. The code generator will produce an `object` instead of a `data class`.

---

## Step 2: Create Sentence YAML Files (per language)

Create a file for each language you want to support. The filename **must** match the `id` from step 1.

### `app/src/main/sentences/en/todo.yml`

```yaml
create:
  - create|add|make a? (to do|todo|task) (item|entry|note)?  .note_text.?
  - (add|put) .note_text.? (to|on|in) my? (to do|todo|task) list?
```

### Sentence syntax rules

| Pattern | Meaning | Example |
|---|---|---|
| `word` | Required literal word | `create` |
| `word1\|word2` | Alternatives (OR) | `create\|add\|make` |
| `word?` | Optional word | `item?` |
| `(group)` | Grouping (for alternatives/optionality) | `(to do\|todo)` |
| `.captureName.` | Capturing group (captures remaining text) | `.note_text.` |
| `<s?>` | Optional suffix character | `notification<s?>` |

The YAML key (`create`) **must** match a sentence `id` from `skill_definitions.yml`. Every sentence ID defined in the schema must have at least one pattern in every language file that includes this skill.

> **Tip:** You don't need to add all languages at once. If a language folder doesn't have a `todo.yml`, the skill simply won't be available for that language (the `build()` method returns `null`).

---

## Step 3: Create the Kotlin Skill Package

Create a new package: `app/src/main/kotlin/org/stypox/dicio/skills/todo/`

### 3a. `TodoInfo.kt` — SkillInfo (metadata + factory)

```kotlin
package org.stypox.dicio.skills.todo

import android.content.Context
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Checklist
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.vector.rememberVectorPainter
import org.dicio.skill.context.SkillContext
import org.dicio.skill.skill.Skill
import org.dicio.skill.skill.SkillInfo
import org.stypox.dicio.R
import org.stypox.dicio.sentences.Sentences

object TodoInfo : SkillInfo("todo") {

    // Human-readable name shown in settings
    override fun name(context: Context) =
        context.getString(R.string.skill_name_todo)

    // Example sentence shown in "What I can do" screen
    override fun sentenceExample(context: Context) =
        context.getString(R.string.skill_sentence_example_todo)

    // Icon shown next to the skill in the UI
    @Composable
    override fun icon() =
        rememberVectorPainter(Icons.Default.Checklist)

    // Factory method: build the Skill instance, or return null if unavailable
    override fun build(ctx: SkillContext): Skill<*>? {
        // Sentences.Todo is auto-generated. [language] returns null if unsupported.
        val data = Sentences.Todo[ctx.sentencesLanguage] ?: return null
        return TodoSkill(TodoInfo, data)
    }

    // Optional: if your skill needs runtime permissions, override neededPermissions:
    // override val neededPermissions = listOf(PERMISSION_...)

    // Optional: if your skill has user-configurable settings, override renderSettings:
    // override val renderSettings: @Composable () -> Unit get() = @Composable { ... }
}
```

**Key points:**
- The `id` passed to `SkillInfo("todo")` must be unique across all skills.
- `Sentences.Todo` is auto-generated by the compiler plugin from your YAML.
- `Sentences.Todo[ctx.sentencesLanguage]` returns `StandardRecognizerData<Sentences.Todo>?` — `null` means the user's language isn't supported.
- The `build()` method is where you check hardware availability, language support, etc.

---

### 3b. `TodoSkill.kt` — Skill (scoring + output generation)

```kotlin
package org.stypox.dicio.skills.todo

import org.dicio.skill.context.SkillContext
import org.dicio.skill.skill.SkillInfo
import org.dicio.skill.skill.SkillOutput
import org.dicio.skill.standard.StandardRecognizerData
import org.dicio.skill.standard.StandardRecognizerSkill
import org.stypox.dicio.sentences.Sentences.Todo

class TodoSkill(
    correspondingSkillInfo: SkillInfo,
    data: StandardRecognizerData<Todo>,
) : StandardRecognizerSkill<Todo>(correspondingSkillInfo, data) {

    override suspend fun generateOutput(
        ctx: SkillContext,
        inputData: Todo,
    ): SkillOutput {
        // inputData is the auto-generated sealed type. Pattern-match on it:
        return when (inputData) {
            is Todo.Create -> {
                val noteText = inputData.noteText?.trim()
                if (noteText.isNullOrBlank()) {
                    // User said "create a todo" but didn't specify the text.
                    // Ask them for it in a follow-up turn.
                    TodoOutput.AskForNote
                } else {
                    // User said "create a todo buy milk" — we have the text already.
                    // Fire the intent immediately.
                    sendTodoIntent(ctx, noteText)
                    TodoOutput.Created(noteText)
                }
            }
        }
    }

    companion object {
        fun sendTodoIntent(ctx: SkillContext, noteText: String) {
            val intent = android.content.Intent().apply {
                action = "com.microsoft.todos.ADD_TASK"
                // Fallback: use the generic TO_DO intent
                // action = android.content.Intent.ACTION_INSERT
                // type = "vnd.android.cursor.dir/task"
                putExtra("title", noteText)
                flags = android.content.Intent.FLAG_ACTIVITY_NEW_TASK
            }
            try {
                ctx.android.startActivity(intent)
            } catch (e: android.content.ActivityNotFoundException) {
                // TODO app not installed — handled by the output
            }
        }
    }
}
```

**Key points:**
- Extend `StandardRecognizerSkill<Todo>` — this handles `score()` for you by delegating to the generated `StandardRecognizerData`.
- `generateOutput()` is called only when this skill **wins** the ranking. It runs on a background thread.
- `inputData` is the auto-generated sealed type. For our schema with one sentence `create` having a capture `note_text`, the generated type is `Todo.Create(noteText: String?)`.
- The capture field name is converted from `snake_case` to `camelCase` by the code generator.

---

### 3c. `TodoOutput.kt` — SkillOutput (speech + UI + interaction plan)

```kotlin
package org.stypox.dicio.skills.todo

import androidx.compose.runtime.Composable
import org.dicio.skill.context.SkillContext
import org.dicio.skill.skill.InteractionPlan
import org.dicio.skill.skill.SkillOutput
import org.stypox.dicio.R
import org.stypox.dicio.io.graphical.HeadlineSpeechSkillOutput
import org.stypox.dicio.io.graphical.Headline
import org.stypox.dicio.util.getString

sealed interface TodoOutput : SkillOutput {

    // --- Case 1: Note text was provided inline, TODO was created ---
    data class Created(val noteText: String) : TodoOutput, HeadlineSpeechSkillOutput {
        override fun getSpeechOutput(ctx: SkillContext): String =
            ctx.getString(R.string.skill_todo_created, noteText)
        // HeadlineSpeechSkillOutput provides a default GraphicalOutput that
        // just renders getSpeechOutput() as a headline. No need to override.
    }

    // --- Case 2: No note text was provided, ask the user ---
    data object AskForNote : TodoOutput {
        override fun getSpeechOutput(ctx: SkillContext): String =
            ctx.getString(R.string.skill_todo_what_note)

        @Composable
        override fun GraphicalOutput(ctx: SkillContext) {
            Headline(text = getSpeechOutput(ctx))
        }

        // THIS IS THE KEY PART FOR MULTI-TURN CONVERSATIONS:
        override fun getInteractionPlan(ctx: SkillContext): InteractionPlan {
            return InteractionPlan.StartSubInteraction(
                reopenMicrophone = true,  // auto-start listening for the follow-up
                nextSkills = listOf(
                    TodoCollectNoteSkill(TodoInfo)
                ),
            )
        }
    }

    // --- Case 3: The follow-up completed ---
    data class CollectedAndCreated(val noteText: String) : TodoOutput, HeadlineSpeechSkillOutput {
        override fun getSpeechOutput(ctx: SkillContext): String =
            ctx.getString(R.string.skill_todo_created, noteText)
    }

    // --- Case 4: TODO app not found ---
    data object AppNotFound : TodoOutput, HeadlineSpeechSkillOutput {
        override fun getSpeechOutput(ctx: SkillContext): String =
            ctx.getString(R.string.skill_todo_app_not_found)
    }
}
```

**Key points:**
- `SkillOutput` has three methods to implement:
  - `getSpeechOutput()` → text spoken aloud (and shown in TTS snackbar/toast)
  - `GraphicalOutput()` → `@Composable` UI rendered in the conversation card
  - `getInteractionPlan()` → defaults to `FinishInteraction` (one-shot). Override for multi-turn.
- `HeadlineSpeechSkillOutput` is a convenience interface: it auto-implements `GraphicalOutput()` as a centered headline of the speech text.
- Use `sealed interface` to model all output variants.

---

### 3d. `TodoCollectNoteSkill.kt` — Follow-up Skill (multi-turn)

This is the "second turn" skill — it receives whatever the user says next and treats it as the note text.

```kotlin
package org.stypox.dicio.skills.todo

import org.dicio.skill.context.SkillContext
import org.dicio.skill.skill.SkillOutput
import org.stypox.dicio.util.RecognizeEverythingSkill

class TodoCollectNoteSkill(
    correspondingSkillInfo: TodoInfo,
) : RecognizeEverythingSkill(correspondingSkillInfo) {
    // RecognizeEverythingSkill.score() returns AlwaysBestScore with
    // the raw input string as inputData. This means any user utterance
    // will be captured as the note text.

    override suspend fun generateOutput(
        ctx: SkillContext,
        inputData: String,   // the raw user utterance
    ): SkillOutput {
        val noteText = inputData.trim()
        if (noteText.isBlank()) {
            return TodoOutput.AskForNote  // ask again
        }

        try {
            TodoSkill.sendTodoIntent(ctx, noteText)
            return TodoOutput.CollectedAndCreated(noteText)
        } catch (e: android.content.ActivityNotFoundException) {
            return TodoOutput.AppNotFound
        }
    }
}
```

**Key points:**
- `RecognizeEverythingSkill` is a utility base class that matches **any** input with `AlwaysBestScore`. Its `InputData` type is `String` (the raw utterance).
- Because `AskForNote.getInteractionPlan()` returns `StartSubInteraction(nextSkills = listOf(TodoCollectNoteSkill(...)))`, the `SkillRanker` will push this skill onto its batch stack. On the next user utterance, it will be tried first (and will always match).
- The `InteractionPlan` returned by `CollectedAndCreated` defaults to `FinishInteraction`, so the conversation ends.

---

## Step 4: Register the Skill in `SkillHandler`

**File:** `app/src/main/kotlin/org/stypox/dicio/eval/SkillHandler.kt`

Add your `TodoInfo` to the `allSkillInfoList`:

```kotlin
import org.stypox.dicio.skills.todo.TodoInfo

// Inside SkillHandler class:
val allSkillInfoList = listOf(
    WeatherInfo,
    SearchInfo,
    LyricsInfo,
    OpenInfo,
    CalculatorInfo,
    NavigationInfo,
    TelephoneInfo,
    TimerInfo,
    CurrentTimeInfo,
    MediaInfo,
    JokeInfo,
    ListeningInfo(dataStore),
    TranslationInfo,
    NotifyInfo,
    FlashlightInfo,
    TodoInfo,           // ← ADD THIS
)
```

This is the **only registration step** needed. The `SkillHandler` will:
1. Call `TodoInfo.build(ctx)` to get a `TodoSkill` instance (or `null` if unsupported)
2. Feed it to the `SkillRanker` which scores it against user input
3. If it wins, the `SkillEvaluator` calls `generateOutput()`

---

## Step 5: Add String Resources

**File:** `app/src/main/res/values/strings.xml`

```xml
<!-- Todo skill -->
<string name="skill_name_todo">Create TODO</string>
<string name="skill_sentence_example_todo">Create a todo item</string>
<string name="skill_todo_created">Added "%1$s" to your TODO list</string>
<string name="skill_todo_what_note">What should the note say?</string>
<string name="skill_todo_app_not_found">No TODO app found on your device</string>
```

For other languages, add translations in the corresponding `values-XX/strings.xml` files.

---

## Step 6: Build & Verify

```bash
# Build the project (this triggers the sentences compiler plugin)
./gradlew :app:assembleDebug

# If the sentence YAML has syntax errors, the build will fail with a clear message.
# Check that the generated Sentences.kt includes your skill:
find app/build -name "Sentences.kt" -exec grep -l "Todo" {} \;
```

After building, you can verify:
1. The generated `Sentences.kt` has a `sealed interface Todo` with a `data class Create(val noteText: String?)` inside.
2. Install on a device/emulator and say *"create a todo buy milk"* — the intent should fire.
3. Say *"create a todo"* (without note text) — Dicio should ask *"What should the note say?"* and reopen the microphone.

---

## Appendix A: Sentence Syntax Reference

| Syntax | Description | Example |
|---|---|---|
| `word` | Required literal word | `create` → matches "create" |
| `word1\|word2\|word3` | Alternatives | `create\|add\|make` → matches any one |
| `word?` | Optional word | `the?` → matches with or without "the" |
| `(...)` | Grouping | `(to do\|todo)` → matches "to do" or "todo" |
| `(...)?` | Optional group | `(item\|entry)?` → whole group is optional |
| `.name.` | String capture | `.note_text.` → captures remaining text |
| `<s?>` | Optional suffix | `notification<s?>` → "notification" or "notifications" |

Captures can be typed in `skill_definitions.yml`:
- `string` — raw text captured as `String?`
- `number` — parsed via dicio-numbers as `Number?`
- `duration` — parsed as `java.time.Duration?`
- `date_time` — parsed as `java.time.LocalDateTime?`

---

## Appendix B: InteractionPlan Options

Return these from `SkillOutput.getInteractionPlan()` to control conversation flow:

| Plan | Effect |
|---|---|
| `FinishInteraction` | **(default)** Ends the conversation. Removes all batches from the stack. |
| `Continue(reopenMicrophone)` | Keeps current next-skills on the stack. Useful for "try again" flows. |
| `StartSubInteraction(reopenMicrophone, nextSkills)` | Pushes a new batch of skills onto the stack. Those skills get first priority on the next input. |
| `ReplaceSubInteraction(reopenMicrophone, nextSkills)` | Pops the top batch, then pushes a new one. Used by the telephone skill for confirmation. |
| `FinishSubInteraction(reopenMicrophone)` | Pops the top batch but keeps the rest. Returns to the parent conversation level. |

Setting `reopenMicrophone = true` will automatically start listening for the next utterance after TTS finishes speaking.

---

## Appendix C: Permissions

If your skill needs Android permissions, override `neededPermissions` in your `SkillInfo`:

```kotlin
override val neededPermissions = listOf(
    Permission.NormalPermission(
        name = R.string.perm_my_permission,
        id = Manifest.permission.MY_PERMISSION,
    )
)
```

For "secure" permissions (ones that require navigating to system settings):

```kotlin
Permission.SecurePermission(
    name = R.string.perm_notification_listener,
    id = "enabled_notification_listeners",
    settingsAction = "android.settings.ACTION_NOTIFICATION_LISTENER_SETTINGS",
)
```

The `SkillEvaluator` will automatically request these permissions when the skill is first invoked.

---

## Quick Reference: File Checklist

- [ ] `app/src/main/sentences/skill_definitions.yml` — Add skill definition
- [ ] `app/src/main/sentences/en/todo.yml` — Add English sentence patterns
- [ ] `app/src/main/kotlin/.../skills/todo/TodoInfo.kt` — SkillInfo object
- [ ] `app/src/main/kotlin/.../skills/todo/TodoSkill.kt` — Skill class
- [ ] `app/src/main/kotlin/.../skills/todo/TodoOutput.kt` — SkillOutput sealed interface
- [ ] `app/src/main/kotlin/.../skills/todo/TodoCollectNoteSkill.kt` — Follow-up skill (if multi-turn)
- [ ] `app/src/main/kotlin/.../eval/SkillHandler.kt` — Register in `allSkillInfoList`
- [ ] `app/src/main/res/values/strings.xml` — Add string resources

---

## Appendix D: Discovering & Sending Intents to External Apps

A very common pattern for a Dicio skill is: the user says something, Dicio collects any needed data, and then **fires an Android `Intent`** to hand the work off to another app. Three of Dicio's built-in skills already do this:

| Skill | Intent Used | File |
|---|---|---|
| **Navigation** | `ACTION_VIEW` with a `geo:` URI | `NavigationSkill.kt` |
| **Telephone** | `ACTION_CALL` with a `tel:` URI | `TelephoneSkill.kt` |
| **Open** | `ACTION_MAIN` + `CATEGORY_LAUNCHER` via `getLaunchIntentForPackage()` | `OpenSkill.kt` |

This appendix covers (1) how to discover what intents a target app supports, and (2) how to fire them correctly from a Dicio skill.

---

### D.1 — How to Discover an App's Intents

Android apps expose intents via `<intent-filter>` declarations in their `AndroidManifest.xml`. There are several ways to find them.

#### Method 1: Read the App's Official Documentation / Developer Docs

The best starting point. Many apps document their supported intents:

- **Google Maps / Waze**: [Google Maps Intents documentation](https://developers.google.com/maps/documentation/android-sdk/intents)
- **Standard Android intents**: [Common Intents guide](https://developer.android.com/guide/components/intents-common)
- **Microsoft To Do / Todoist / TickTick**: Check their developer/API docs or GitHub repos.

> **Tip:** Even when an app doesn't have formal docs, check their GitHub issues — developers often explain supported intents in issue replies.

#### Method 2: Use `adb` to Dump the Manifest

If the app is installed on a device/emulator, you can extract its manifest:

```bash
# Find the package name
adb shell pm list packages | grep -i "todo\|microsoft"

# Dump the full manifest
adb shell pm dump com.microsoft.todos | grep -A 20 "intent-filter"

# Or dump just the resolved activities for a specific action
adb shell pm query-activities --brief -a android.intent.action.INSERT
```

This shows you every `<intent-filter>` the app declares — actions, categories, data URIs, and MIME types.

#### Method 3: Use `PackageManager` at Runtime

You can query the device programmatically from within your skill (or a scratch activity) to find out what responds to a given intent:

```kotlin
// Find all apps that handle a specific action
val intent = Intent("com.microsoft.todos.ADD_TASK")
val resolveInfos = ctx.android.packageManager
    .queryIntentActivities(intent, PackageManager.MATCH_DEFAULT_ONLY)

for (info in resolveInfos) {
    Log.d("IntentDiscovery",
        "${info.activityInfo.packageName} / ${info.activityInfo.name}")
}
```

This is exactly the technique the **Open** skill uses to find launchable apps.

#### Method 4: Inspect the APK Directly

If you have the APK file, you can decompile and read the manifest:

```bash
# Using apktool
apktool d com.microsoft.todos.apk -o todos_decompiled
cat todos_decompiled/AndroidManifest.xml | grep -B5 -A10 "intent-filter"

# Using aapt2 (part of Android SDK build-tools)
aapt2 dump xmltree com.microsoft.todos.apk --file AndroidManifest.xml
```

#### Method 5: Use a Manifest Viewer App

Install an app like **"App Manager"** (F-Droid) or **"Manifest Viewer"** on your device. These let you browse any installed app's manifest graphically, including all exported activities and their intent filters.

#### Method 6: Try Standard/Generic Intents First

Before looking for app-specific intents, check if a **standard Android intent** does the job. These work across many apps:

| Goal | Standard Intent | Data/Extras |
|---|---|---|
| Open a URL | `ACTION_VIEW` | `data = Uri.parse(url)` |
| Navigate to a location | `ACTION_VIEW` | `data = Uri.parse("geo:0,0?q=address")` |
| Send an email | `ACTION_SENDTO` | `data = Uri.parse("mailto:...")` |
| Make a phone call | `ACTION_CALL` | `data = Uri.parse("tel:...")` |
| Share text | `ACTION_SEND` | `putExtra(EXTRA_TEXT, "...")`, `type = "text/plain"` |
| Create a calendar event | `ACTION_INSERT` | `type = "vnd.android.cursor.dir/event"`, extras for title/begin/end |
| Create a note/task | `ACTION_INSERT` | `type = "vnd.android.cursor.dir/task"` (not universally supported) |
| Open settings | `ACTION_APPLICATION_DETAILS_SETTINGS` | `data = Uri.parse("package:com.example.app")` |

> **The Navigation skill** in Dicio is a great example: it uses the generic `ACTION_VIEW` with a `geo:` URI, which works with Google Maps, OsmAnd, Waze, or any map app the user has installed.

---

### D.2 — How to Send an Intent from a Dicio Skill

Once you know the intent structure, sending it from `generateOutput()` is straightforward. Here are the patterns used in the Dicio codebase, from simplest to most robust.

#### Pattern 1: Simple Implicit Intent (like NavigationSkill)

Use when any app can handle the action — you don't care which one.

```kotlin
override suspend fun generateOutput(ctx: SkillContext, inputData: MyData): SkillOutput {
    val intent = Intent(Intent.ACTION_VIEW, Uri.parse("geo:0,0?q=Vancouver"))
    intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
    ctx.android.startActivity(intent)
    return MyOutput.Success("Navigating...")
}
```

> **Critical:** Always set `FLAG_ACTIVITY_NEW_TASK`. The skill runs on a background thread without an Activity context, so Android requires this flag.

#### Pattern 2: App-Specific Intent (like TelephoneSkill)

Use when targeting a specific app or using a non-standard action.

```kotlin
fun sendTodoIntent(ctx: SkillContext, noteText: String) {
    val intent = Intent().apply {
        // App-specific action (found via manifest inspection)
        action = "com.microsoft.todos.ADD_TASK"
        putExtra("title", noteText)
        putExtra("notes", "Created by Dicio voice assistant")
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
    }
    ctx.android.startActivity(intent)
}
```

#### Pattern 3: Targeted with Package Name

If you know the exact package but the action is generic:

```kotlin
val intent = Intent(Intent.ACTION_INSERT).apply {
    type = "vnd.android.cursor.dir/task"
    `package` = "com.microsoft.todos"  // force this specific app
    putExtra("title", noteText)
    flags = Intent.FLAG_ACTIVITY_NEW_TASK
}
ctx.android.startActivity(intent)
```

#### Pattern 4: Fallback Chain (most robust)

Try the specific intent first, fall back to a generic one, and handle the case where nothing is installed:

```kotlin
fun sendTodoIntent(ctx: SkillContext, noteText: String): TodoResult {
    // Try 1: Microsoft To Do specific intent
    val specificIntent = Intent("com.microsoft.todos.ADD_TASK").apply {
        putExtra("title", noteText)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
    }
    if (specificIntent.resolveActivity(ctx.android.packageManager) != null) {
        ctx.android.startActivity(specificIntent)
        return TodoResult.SUCCESS
    }

    // Try 2: Generic task-creation intent (Todoist, TickTick, etc.)
    val genericIntent = Intent(Intent.ACTION_INSERT).apply {
        type = "vnd.android.cursor.dir/task"
        putExtra("title", noteText)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
    }
    if (genericIntent.resolveActivity(ctx.android.packageManager) != null) {
        ctx.android.startActivity(genericIntent)
        return TodoResult.SUCCESS
    }

    // Try 3: Share as text to any app
    val shareIntent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        putExtra(Intent.EXTRA_TEXT, noteText)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
    }
    if (shareIntent.resolveActivity(ctx.android.packageManager) != null) {
        ctx.android.startActivity(
            Intent.createChooser(shareIntent, "Add TODO via").apply {
                flags = Intent.FLAG_ACTIVITY_NEW_TASK
            }
        )
        return TodoResult.SHARED
    }

    return TodoResult.NO_APP
}
```

---

### D.3 — Important Considerations

#### Always Handle `ActivityNotFoundException`

Even if `resolveActivity()` returns non-null, the launch can still fail (e.g. the app was uninstalled between the check and the launch). Always wrap in a try-catch:

```kotlin
try {
    ctx.android.startActivity(intent)
} catch (e: ActivityNotFoundException) {
    return MyOutput.AppNotFound
}
```

#### Android 11+ Package Visibility

Starting with Android 11 (API 30), `queryIntentActivities()` and `resolveActivity()` return empty results unless you declare which packages or intents you query in your manifest.

If your skill queries for specific packages or actions, add to `app/src/main/AndroidManifest.xml`:

```xml
<queries>
    <!-- Query for a specific package -->
    <package android:name="com.microsoft.todos" />

    <!-- Or query for a specific intent action -->
    <intent>
        <action android:name="com.microsoft.todos.ADD_TASK" />
    </intent>

    <!-- Or query for generic intents by type -->
    <intent>
        <action android:name="android.intent.action.INSERT" />
        <data android:mimeType="vnd.android.cursor.dir/task" />
    </intent>
</queries>
```

> **Note:** The existing **Open** skill works around this by using `queryIntentActivities` with `ACTION_MAIN` + `CATEGORY_LAUNCHER`, which is exempt from the visibility restrictions. Your custom intents will likely need the `<queries>` block.

#### Intent Extras Vary by App

Different apps expect different extras for the same conceptual action. For example, to create a task:

| App | Action / Extras |
|---|---|
| **Microsoft To Do** | Action: `com.microsoft.todos.ADD_TASK`, Extra: `title` |
| **Todoist** | Action: `ACTION_SEND`, Extra: `EXTRA_TEXT` (with special prefix syntax) |
| **Google Tasks** | No public intent API (use `ACTION_VIEW` with a deep link) |
| **TickTick** | Action: `ACTION_SEND`, Extra: `EXTRA_TEXT`, Type: `text/plain` |

The safest approach is the **fallback chain** (Pattern 4 above).

#### Don't Block the UI Thread

`generateOutput()` already runs on `Dispatchers.Default` (a background thread). Calling `startActivity()` is safe from here — but if you need to do any setup that must run on the main thread (rare), use:

```kotlin
kotlinx.coroutines.withContext(Dispatchers.Main) {
    ctx.android.startActivity(intent)
}
```

---

### D.4 — Full Example: "Send a WhatsApp Message" Skill

Here's a condensed example of a skill that sends a WhatsApp message, demonstrating intent discovery → intent sending → error handling:

```kotlin
// In your Skill's generateOutput():
override suspend fun generateOutput(ctx: SkillContext, inputData: Whatsapp): SkillOutput {
    val message = when (inputData) {
        is Whatsapp.Send -> inputData.message?.trim()
    } ?: return WhatsappOutput.NoMessage

    // WhatsApp documents this intent on their FAQ:
    // https://faq.whatsapp.com/5913398998672934
    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        `package` = "com.whatsapp" // target WhatsApp specifically
        putExtra(Intent.EXTRA_TEXT, message)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
    }

    return try {
        ctx.android.startActivity(intent)
        WhatsappOutput.Sent(message)
    } catch (e: ActivityNotFoundException) {
        WhatsappOutput.AppNotFound
    }
}
```

### D.5 — Quick Reference: Intent Discovery Cheat Sheet

| Method | When to Use | Command / Tool |
|---|---|---|
| Official docs | Always start here | Google "[AppName] android intents" |
| `adb shell pm dump` | App installed, no docs | `adb shell pm dump <pkg> \| grep -A20 intent-filter` |
| `PackageManager` query | Runtime discovery | `packageManager.queryIntentActivities(intent, 0)` |
| APK decompilation | No device, have APK | `apktool d app.apk` → read `AndroidManifest.xml` |
| Manifest viewer app | Quick on-device browsing | Install "App Manager" from F-Droid |
| Standard intents | Broad compatibility needed | [Android Common Intents docs](https://developer.android.com/guide/components/intents-common) |
