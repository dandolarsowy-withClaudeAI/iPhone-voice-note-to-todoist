# 🎙️ iPhone Voice Note → Obsidian via Whisper + Todoist
**One tap on iPhone → voice recording → AI transcription → lands in your inbox.**
No files. No iCloud sync bugs. No `.txt` extensions. Just a task in Todoist with the full transcription in the description, ready for your inbox workflow to process.

---

## Why this exists

My original goal was to save voice notes directly to Obsidian from my iPhone. Tap, speak, done — the transcription lands as a `.md` file in my vault. Sounds simple. It's not.

Two unfixable iOS bugs block every file-based approach:
1. **iOS Shortcuts always appends `.txt`** to files saved via "Save File", regardless of what extension you specify. Your `note.md` becomes `note.txt`. Obsidian ignores it. ([documented bug, been around for years](https://talk.automators.fm/t/shortcuts-always-appends-txt-to-any-file-bookmarks-created-in-shortcuts/5942))
2. **iCloud sync delay** — even when the file saves correctly, Obsidian can take 20 minutes to several hours to see it. Sometimes it never arrives. ([Obsidian Forum thread](https://forum.obsidian.md/t/apple-shortcut-to-capture-text-by-editing-md-files-directly-not-reflected-in-mobile-vault-instantly-avaiable-on-laptop/98225))

These aren't configuration issues. They're platform limitations with no workaround.

So instead of fighting the file system, I changed the question: **does the voice note actually need to be a file?**

My real goal wasn't "file in Obsidian" — it was "thought captured somewhere I actually process things." I use Todoist as my inbox. Claude connects Todoist to Obsidian. So: POST to Todoist API → zero files → zero iOS file bugs → thought captured.

---

## The problem this solves

You want to capture a thought by voice on your iPhone and have it end up in Obsidian. Sounds simple. It's not.

The "obvious" path — Record → Whisper API → Save File to iCloud → Obsidian — has two **unfixable iOS bugs**:
1. **Shortcuts always appends `.txt`** to files saved via "Save File", regardless of what extension you put in the subpath. Your `note.md` becomes `note.txt`. Obsidian ignores it.
2. **iCloud sync delay** — even when the file saves correctly, it can take 20 minutes to several hours before Obsidian sees it. Sometimes it never arrives.

These aren't configuration issues. They're documented iOS limitations that the community has been hitting for years.

**This shortcut sidesteps both problems entirely** by sending a POST request to the Todoist API instead of saving a file. No files = no file bugs.

---

## How it works

```
[Tap] → Record audio → Whisper API → Extract text → POST to Todoist → Notification ✓
```

The transcription lands as a task in your chosen Todoist project (title = date, description = full transcription). From there, you process it however you want — manually, or with an automated inbox workflow.

---

## What you need

- **OpenAI account** with API key (`sk-...`) and a few dollars of credit (~$0.006/min, so $5 lasts years)
- **Todoist account** (free tier works) with an API token
- **Shortcuts app** on iPhone (pre-installed)

---

## The Shortcut — 8 steps

Build this in the Shortcuts app on Mac (it syncs to iPhone automatically).

| # | Action | Configuration |
|---|---|---|
| 1 | **Record Audio** | Start: immediately, Stop: on tap |
| 2 | **Get Contents of URL** (Whisper) | See below |
| 3 | **Get Dictionary Value** | Key: `text`, Dictionary: `URL Contents` |
| 4 | **Set Variable** | Name: `Transcription`, Value: chip from step 3 |
| 5 | **Format Date** | Current date, Custom format: `yyyy-MM-dd HH:mm` |
| 6 | **Set Variable** | Name: `DateTitle`, Value: `Formatted Date` chip |
| 7 | **Get Contents of URL** (Todoist) | See below |
| 8 | **Show Notification** | `Added to Todoist ✓` |

### Step 2 — Whisper API call
- URL: `https://api.openai.com/v1/audio/transcriptions`
- Method: POST
- Headers: `Authorization` → `Bearer sk-YOUR-KEY`
- Request body: **Form**
  - `model` → Text → `whisper-1`
  - `language` → Text → `pl` (or your language)
  - `file` → File → [Recording] chip from step 1

### Step 7 — Todoist API call
- URL: `https://api.todoist.com/api/v1/tasks`
- Method: POST
- Headers:
  - `Authorization` → `Bearer YOUR-TODOIST-TOKEN`
  - `Content-Type` → `application/json`
- Request body: **JSON**
  - `content` → Text → `🎙️ Voice note ` + [DateTitle] chip
  - `description` → [Transcription] chip
  - `project_id` → Text → `YOUR-PROJECT-ID`

**How to find your project ID:** In Todoist, open the project → copy the URL → the long number at the end is the ID.

**Todoist API token:** Settings → Integrations → Developer → API token. Don't paste it in chat anywhere — paste directly into the shortcut.

---

## Getting it on iPhone

Build on Mac in the Shortcuts app. It syncs to iPhone via iCloud automatically (the shortcut itself syncs fine — it's file *saving* that's broken, not shortcut syncing).

Trigger options:
- **Siri:** "Hey Siri, Voice Note"
- **Action Button** (iPhone 15 Pro / 16): Settings → Action Button → Shortcut → Voice Note
- **Back Tap:** Settings → Accessibility → Touch → Back Tap → Voice Note
- **Lock Screen Widget:** Edit lock screen → Shortcuts widget → Voice Note

---

## The full journey (or: why this took 6 sessions)

This shortcut looks simple in hindsight. Getting here was not.

### What we tried first (and why it failed)

**Attempt 1 — Save File to iCloud Drive → Obsidian**
This worked perfectly on Mac. Four successful tests on June 17th: `.md` files with correct timestamps landing in `_VOICE/`. Then we tried to port it to iPhone.

First problem: the files showed up as `.txt` instead of `.md`. Turned out to be a [known iOS Shortcuts bug](https://talk.automators.fm/t/shortcuts-always-appends-txt-to-any-file-bookmarks-created-in-shortcuts/5942) — when you target iCloud Drive via "Save File", iOS ignores your extension and appends `.txt`.

We tried:
- Setting the subpath explicitly → still `.txt`
- Using "Set Name" action before "Save File" → silent failure, no file at all
- Empty subpath → silent failure
- Various chip combinations → more silent failures

**Attempt 2 — "Na moim iPhonie → Obsidian" (On My iPhone → Obsidian)**
The Obsidian forum suggested saving to the local app container instead of iCloud Drive, letting the app handle sync itself. We updated the shortcut. The file still didn't appear.

Bash diagnosis revealed the `_VOICE` folder hadn't been modified since the last successful Mac test. The file went... somewhere. Not the vault.

**The diagnosis that changed everything**
After 10+ failed test variants across 3 sessions, we did a thorough research pass across Obsidian Forum, Automators.fm, ThoughtAsylum, and the Actions for Obsidian docs.

Conclusion: **Two separate unfixable iOS bugs**, not our configuration:
1. iOS Shortcuts appends `.txt` to any file saved via "Save File" to iCloud Drive
2. The "On My iPhone → Obsidian" path is the local app container — not accessible from iCloud sync

Three alternative paths were documented:
- **A)** `obsidian://new` URI scheme (replace only the last step)
- **B)** Actions for Obsidian (paid app, most reliable)
- **C)** Todoist API (no files at all)

**The decision: Todoist API**
The goal isn't "file in Obsidian" — the goal is "capture a thought so it doesn't get lost and lands somewhere I process." Todoist inbox is already that place. Claude connects Todoist to Obsidian as part of the daily workflow. POST to API = zero file system involvement = zero iOS file bugs.

New shortcut built in one session. Worked on first test, on both Mac and iPhone.

---

## Why this approach wins

| Approach | Mac | iPhone | Reliability |
|---|---|---|---|
| Save File → iCloud Drive | ✅ | ❌ .txt bug | Low |
| obsidian:// URI | ✅ | ✅ | Medium (Obsidian opens in foreground) |
| Actions for Obsidian | ✅ | ✅ | High (paid app) |
| **Todoist API POST** | **✅** | **✅** | **High (no files)** |

The Todoist approach has one additional advantage: the transcription lands in an inbox you're probably already using. You're not creating a parallel system — you're feeding your existing workflow.

---

## Todoist limits (checked June 2026)

- Task title (content): 500 characters
- Task description: **16,383 characters** (~2,700 words)
- A typical 5-minute voice note transcription: ~800 words

You won't hit the limit with normal use.

---

## If you don't use Todoist

The same pattern works with any service that has a REST API:
- **Notion:** POST to Notion API, create a page in your inbox database
- **Airtable:** POST to Airtable API, add a row
- **Webhook:** POST to Make/Zapier webhook, route wherever you want
- **Obsidian directly:** Use `obsidian://new` URI with URL-encoded content (works, but Obsidian opens in foreground)

Steps 1–4 (record + Whisper + extract text + set variable) stay identical. Only step 7 changes.

---

## Debugging

**Shortcut runs but Todoist task doesn't appear**
→ Check your API token — paste it again, watch for leading/trailing spaces
→ Try the fallback endpoint: `https://api.todoist.com/rest/v2/tasks` (same body)
→ Check if your project_id is correct — open the project in browser, copy the ID from URL

**Whisper returns empty transcription**
→ Check your OpenAI billing — no credit = silent failure, no error shown in Shortcuts
→ Check that the `file` field in the form body is set to "File" type (not "Text")

**"Network connection lost" during Whisper call**
→ Whisper API call takes 5–15 seconds; if connection drops mid-call, the shortcut stops silently
→ Test on stable WiFi first

**Wrong language transcription**
→ Change `language` field to your language code (`en`, `de`, `fr`, etc.)
→ Or remove the `language` field entirely — Whisper auto-detects (slightly slower)

---

## The Mac-working-iPhone-not pattern

If you're debugging and it works on Mac but not iPhone — the most common cause is an action that requires macOS. Look for any step with a warning icon saying "Requires different device." The usual culprit: Run Shell Script (blocked on iOS entirely).

---

## Resources

- [Todoist REST API v2 docs](https://developer.todoist.com/rest/v2/)
- [OpenAI Whisper API docs](https://platform.openai.com/docs/guides/speech-to-text)
- [iOS Shortcuts .txt bug thread — Automators.fm](https://talk.automators.fm/t/shortcuts-always-appends-txt-to-any-file-bookmarks-created-in-shortcuts/5942)
- [iCloud sync delay — Obsidian Forum](https://forum.obsidian.md/t/apple-shortcut-to-capture-text-by-editing-md-files-directly-not-reflected-in-mobile-vault-instantly-avaiable-on-laptop/98225)
- [Actions for Obsidian](https://actions.work) (paid, most reliable file-based alternative)

---

## Built with AI

This workflow was built entirely by **Claude Sonnet 4.6** (supported by Claude Opus) — Anthropic's AI assistant running in Cowork mode.

I don't write code. My job was to think, test, hit walls, pivot, and ask the right questions. Claude did the rest — research, debugging, building, documenting.

If you're not a developer but have a problem worth solving: you don't need to learn to code. You need to learn to think out loud with the right AI.

---

*If this saved you time — no need to buy me a coffee. Just be a good human: donate food to a shelter dog, take one for a walk, and don't walk past a hungry person without stopping.*
