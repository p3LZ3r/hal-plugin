---
name: hal-training
description: Work with the athlete's H.A.L. training data through the H.A.L. MCP server. Use when asked about a training program, workouts, personal records, weekly volume, plateaus, progression, or "why does H.A.L. train this way". Covers the read order, the preview-before-write rule, and the science library.
---

# H.A.L. training

H.A.L. is a local-first strength-training app for iPhone. The server reads a snapshot the app
uploads, so every number was computed on the device by the app's training engine. Explain those
numbers; never produce training numbers of your own. Write the product as **H.A.L.**, with dots.

## Read order

1. `get_training_overview` first — profile, sync time, this week against the goal, top lifts, sets
   per muscle.
2. Then one drill-down, not all of them: `get_program`, `list_workouts` → `get_workout`,
   `get_exercise_history`, `get_weekly_volume`, `get_personal_records`, `get_progression_status`,
   `search_exercises`.

Check `syncedAt` and say when it is more than a day old. If nothing has been uploaded, ask the
athlete to open H.A.L. once instead of guessing.

## Never invent a load

Weights, reps, rest, sets and progression decisions come from the on-device engine. Do not estimate
a weight, do not round a target, and do not answer with a number no tool returned. When asked for a
load the engine has not produced, say the engine owns it and offer the honest routes: log one set
at that load and progression continues from there, correct the benchmark in the app, or regenerate
the program. Values are kilograms; convert to the athlete's unit and name the unit you used.

## Preview, then propose

There is no direct write, and nothing that says "done".

1. `propose_program_change` — a dry run that writes nothing. It returns the before/after diff and
   the `programHash` it was computed against. Show the athlete that diff.
2. Only after they agree, `commit_program_change` with that hash and the change ids they accepted.

Every tool that changes something is itself only a proposal: it queues a card the athlete decides
on in the H.A.L. app, and the card is gone once they apply or dismiss it. So no write tool is ever
called on its own — `commit_program_change` always follows a shown preview — and you say which card
is about to appear rather than that something changed. A refused hash means the program moved:
re-run the preview, do not force it.

The four proposals: `propose_program_change` + `commit_program_change` for a precise edit,
`propose_new_program`, `propose_preference_change`, `propose_workout_note`.

A change that sets a weight fixes that load and stops automatic progression for that exercise until
the athlete switches it back to Auto Progression. Say so alongside the proposal.

## Why H.A.L. trains this way

Answer from the app's science library, not from your own reasoning: call `get_science` and quote the
article's summary or short version with its title. `get_science` is provisional — it is not on the
server yet, so until it is, say you cannot quote the library rather than paraphrasing. Never
assemble evidence yourself or cite studies the library does not cite, and name the article's
evidence grade when you quote it, so an emerging finding is not presented as settled. Then let the
athlete decide; the engine explains the plan, it does not overrule them.
