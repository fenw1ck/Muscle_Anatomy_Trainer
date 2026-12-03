# NOW: Muscle Anatomy Trainer

The quick read. Read this first; open the longer notes only for the part your work touches.

Updated: 2 Dec 2026

## Goal

Learn every named skeletal muscle (227 at Expert, each counted once) on an interactive body: where it is, its origin, insertion and action, and how to say it, through Learn, Practice, Speed run, a massage trainer and a guided Meditate mode with a recorded calm voice.

## Rules

- One `index.html`; the delivered file in the repo is the source of truth.
- Anatomy must be accurate and testable: every muscle reaches each origin and insertion, sits at true size on its own peel-away layer, and lies inside the body outline. Names follow Terminologia Anatomica; official forms are accepted as typed answers.
- Bones are innermost; a muscle behind a solid bone is not painted under it.
- Each muscle once, no left/right. Families (lumbricals, interossei…) are one entry each until the owner decides to split them.
- After changing data or drawings, run the tests in `muscle-expansion-plan.md` (reach, on-bone, hit, inside-outline, level and quiz checks); only intended entries may change.
- Voice text lives in `tools/voice_data.py`. Changing a phrase or the muscle list means re-running the Kokoro notebook to record the clips.
- Meditation lines are complete sentences ending in a full stop (no "...", comma or question mark at the end), and two breathing cues never sit back to back.

## Next up (at most three)

When one is done, record it in `muscle-expansion-plan.md` (Status and Phases) and bring the next one up here.

1. Pronunciation fixes: the owner listens to the recorded voice and lists mispronounced words; fix them in `voice_data.py` and re-record. Suggestions also arrive as GitHub Issues titled "Pronunciation: …" (none open on 2 Dec 2026).
2. Owner's decision: split muscle families into their members to reach the "~320" count, or keep 227 (the `split` field already supports it).
3. Optional: real nature recordings in `audio/ambient/` (creek, breeze, birds) to replace the synthesized sounds.

## Where the rest lives

- `muscle-expansion-plan.md`: every decision, phase details, controls, layout, data shape, coordinates, the build chain and tests.
- `phase6-audit.md`: the anatomy audit (names, attachments, drawing checks).
- `meditation-phrases.md`: how a Meditate session is put together and its rules.
