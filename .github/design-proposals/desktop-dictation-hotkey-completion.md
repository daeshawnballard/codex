# Configurable dictation hotkey completion

| | |
| --- | --- |
| Status | Proposal only; this change does not alter the shipped app |
| Tracks | #37705 |
| Related | #37321 (Codex Micro push-to-talk) |
| Surface | Codex Desktop settings and composer |

## Decision requested

Would maintainers accept the behavior contract below for the private Desktop
implementation?

- **Accept:** invite or port the implementation in the Desktop source tree.
- **Adjust:** identify the behavior, naming, or safety constraint to change.
- **Decline:** close the proposal without requiring an implementation review.

The Electron Desktop source is not present in this repository, so this pull
request deliberately stops at a reviewable product and implementation proposal.

## Summary

Add an **After transcription** setting for the hold-to-dictate and toggle
dictation hotkeys:

- **Insert** (default): transcribe into the composer without submitting.
- **Send:** transcribe and submit through the standard composer path.

The setting changes only how a completed transcript is handed to the composer.
After **Send**, the existing Queue/Steer preference remains authoritative.
Dictation into another application remains insert-only so this preference can
never submit an external form or message.

## Proposed settings UI

![Codex Desktop Dictation settings with an After transcription segmented control](assets/desktop-dictation-hotkey-completion-settings.png)

The default remains **Insert**, preserving current behavior for every existing
user. The mockup selects **Send** only to make the proposed state visible.

## Behavior contract

| Context | Setting | Result |
| --- | --- | --- |
| Cursor is outside Codex | Either | Insert transcript at the cursor; never synthesize Enter or submit |
| Codex composer | Insert | Insert transcript and keep the draft editable |
| Codex composer, no active turn | Send | Submit through the normal composer path and start a turn |
| Codex composer, active turn | Send + Queue | Submit through the normal composer path and queue the prompt |
| Codex composer, active turn | Send + Steer | Submit through the normal composer path and steer the turn |
| Empty, cancelled, or failed transcription | Either | Do not insert or send |

```mermaid
flowchart LR
    H["Hold or toggle hotkey stops"] --> T["Transcription succeeds"]
    T --> A{"Target is a Codex composer?"}
    A -- "No" --> I["Insert transcript only"]
    A -- "Yes" --> P{"After transcription"}
    P -- "Insert (default)" --> I
    P -- "Send" --> S["Standard composer submit"]
    S --> R{"Turn running?"}
    R -- "No" --> Start["Start turn"]
    R -- "Yes + Queue" --> Queue["Queue prompt"]
    R -- "Yes + Steer" --> Steer["Steer active turn"]
```

## Desktop implementation sketch

The shipped app already exposes separate **insert** and **send** completion
actions in its dictation flow, including a manual **Transcribe and send** action.
The global-hotkey completion path currently selects **insert**. The smallest
implementation is therefore an app-owned preference read at that boundary:

```ts
const action =
  target.kind === "codex-composer"
    ? settings.dictationHotkeyCompletion
    : "insert";

stopDictation(action);
```

Suggested persistence shape (name is illustrative):

```ts
type DictationHotkeyCompletion = "insert" | "send";
// desktop.dictationHotkeyCompletion ?? "insert"
```

The preference should remain in the existing opaque `desktop.*` namespace.
No new app-server setting type or `turn/queue` RPC is needed. **Send** should
invoke the same composer submission function as the send button so existing
draft handling, Queue/Steer routing, analytics, and accessibility behavior do
not fork.

## Acceptance tests

- The missing preference resolves to **Insert**, and both values persist across
  restart.
- Hold-to-dictate and toggle dictation honor the selected action exactly once
  per recording session.
- A Codex composer transcript remains editable in **Insert** mode.
- **Send** starts a turn while idle and follows Queue/Steer during an active
  turn.
- Dictation targeting another application always inserts and never submits.
- Empty, cancelled, failed, and retried transcriptions never cause a send.
- Existing composer content is handled identically to a send-button submission.

## Risk controls and non-goals

- **Accidental external submission:** fail closed to insert outside the Codex
  composer.
- **Duplicate submission:** bind the completion action to one recording-session
  terminal state.
- **Migration surprise:** default an absent preference to insert.
- **Transcription latency:** valuable but independent; this proposal changes
  completion behavior only.
- **Voice chat:** unchanged.

## Why this proposal is in the public repository

The public app-server already provides the preference and turn-routing seams,
but the final UI and hotkey handler live in the private Desktop source. Keeping
this proposal public gives reviewers a concrete diff, visual, safety contract,
and test matrix while making that implementation boundary explicit.
