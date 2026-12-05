---
name: hal-training
description: Work with the athlete's H.A.L. training data through the H.A.L. MCP server. Use when asked about a training program, workouts, personal records, weekly volume, body measurements, plateaus, progression, or "why does H.A.L. train this way". Covers the read order, the preview-before-write rule, and the science library.
---

# H.A.L. training

H.A.L. is a local-first strength-training app for iPhone. The server reads a snapshot the app
uploads, so every number was computed on the device by the app's training engine. Explain those
numbers; never produce training numbers of your own. Write the product as **H.A.L.**, with dots.

## Read order

1. `get_current_training_context` first — profile, sync time, this week against the goal, top lifts,
   sets per muscle.
2. Then one drill-down, not all of them: `get_program_summary`, `list_workouts` → `get_workout_data`,
   `get_exercise_history`, `get_muscle_volume_report`, `list_personal_bests`,
   `get_exercise_progress`, `search_exercise_library`, `list_body_measurements`,
   `get_sensor_sessions`, `get_sync_status`. Use `get_profile` when the question is about the
   athlete rather than their training: experience, sleep, stress, equipment, weekly targets.

Check `syncedAt` and say when it is more than a day old. If nothing has been uploaded, ask the
athlete to open H.A.L. once instead of guessing.

## Never invent a load

Weights, reps, rest, sets and progression decisions come from the on-device engine. Do not estimate
a weight, do not round a target, and do not answer with a number no tool returned. When asked for a
load the engine has not produced, say the engine owns it and offer the honest routes: log one set
at that load and progression continues from there, correct a benchmark in the app, or regenerate
the program. Values are kilograms; convert to the athlete's unit and name the unit you used.

## Progression is per exercise, and the athlete owns the switch

`get_program_summary` carries a `progressionStatus` for every entry: `enabled`, `disabled`, `skip`
or `skipSwitch`. It is the athlete's control, not a diagnosis.

- `enabled` — the engine picks the load.
- `disabled` — the load is fixed (the app calls this Manual). Say "Manual", not "disabled".
- `skip` — the next increase is skipped once, then it returns to `enabled` by itself.
- `skipSwitch` — skip once and rotate to a different exercise.

Never change one of these yourself unless the athlete asks for exactly that, and never read a
`disabled` entry as a bug in the program.

## Preview, then propose

There is no direct write, and nothing that says "done".

1. A preview or proposal — a dry run that writes nothing. It returns the before/after diff and the
   `programHash` it was computed against. Show the athlete that diff.
2. Only after they agree, `commit_program_change` with that hash and the change ids they accepted.

That two-step is the same for every edit; the previews are typed front doors onto it, so an
assistant that knows "two sets instead of four" does not have to learn the change vocabulary first:
- one program change: `propose_program_change` (any mix of the change kinds)
- exercises: `preview_update_exercise`, `preview_remove_exercise`, `preview_add_exercise`
- days: `preview_rename_day`, `preview_move_day`

`commit_program_change` is what queues the card the athlete decides on in the H.A.L. app; the card is
gone once they apply or dismiss it. So no commit is ever called on its own — it always follows a
preview the athlete has seen — and you say which card is about to appear rather than that something
changed. A refused hash means the program moved: re-run the preview, do not force it.

Whole-program and preference proposals are their own tools and queue their card directly:
`propose_new_program`, `propose_preference_change`, `propose_workout_note`.

Body measurements are written the same way, each queued as a card by its own tool:
`log_body_measurement`, `update_body_measurement`, `delete_body_measurement`. Values are canonical —
kilograms for weight, centimetres for a girth — and a paired kind (arms, forearms, thighs, calves)
needs its side. The athlete can add, correct and remove readings by hand in the app too, so prefer
`list_body_measurements` before proposing a duplicate.

`cancel_proposal` withdraws a card the athlete has not decided on yet.

A change that sets a weight fixes that load and stops automatic progression for that exercise until
the athlete switches it back to Auto Progression. Say so alongside the proposal, and call that state
"Manual", the word the app shows.

## Why H.A.L. trains this way

Answer from the app's science library, not from your own reasoning: call `get_science_articles`
without an `articleId` to list the articles with their summaries and evidence grades, then call it
again with the id of the one that answers the question and quote its summary or short version with
its title. Name the evidence grade when you quote it, so an emerging finding is not presented as
settled. Never assemble evidence yourself or cite studies the library does not cite. Then let the
athlete decide; the engine explains the plan, it does not overrule them.
