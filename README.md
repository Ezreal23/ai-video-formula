[![make.fun · u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Ezreal23/ai-video-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Ezreal23/ai-video-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

# Best AI Video Formula for Animation

A compact, repeatable formula for AI animation video — prompt template,
workflow, tool chain and settings that hold one character, one sound and
one look across every scene — applied to *Milo the Orange Cat and the
Rain Lantern*:

> FORMULA: Milo the Orange Cat and the Rain Lantern.
> CHAR: orange tabby, big green eyes, blue knitted scarf. Sheet: front/side/close-up refs; seed 48151623; ref image in every prompt. Paste sheet verbatim, never re-describe.
> TEMPLATE: [CHAR] + [action] + [setting] + [light/mood] + [style] + [camera]. Style: Pixar-style 3D, soft warm light. 9:16, 24fps.
> TOOLS: Midjourney (stills) > Runway Gen-4 (image-to-video) > ElevenLabs (voice) > CapCut (edit).
> WORKFLOW: 1) sheet+refs 2) still per scene 3) video 5s, camera locked, slow push-in only 4) voice+SFX+music 5) grade+export.
> SOUND: one ElevenLabs voice for Milo (warm meow); rain loop + one piano motif, same stems all scenes.
> S1: Milo walks in gentle rain, lantern unlit, wide shot.
> S2: lantern lights warm gold, rain turns to sparkles, close-up.
> S3: Milo shares light with friends under one big umbrella, group shot.
> CARRY: same seed, ref, voice, LUT every scene; reject any frame where eyes or scarf differ, regenerate same seed+ref.

## Why this formula

- **Character lock:** the sheet is pasted verbatim and never re-described,
  so the model cannot drift Milo's design; one fixed seed and the same
  reference image go into every scene.
- **Sound lock:** one voice for Milo, one rain loop and one piano motif,
  the same stems mixed into every scene — dialogue, SFX and score cannot
  wander apart.
- **Quality lock:** one style (Pixar-style 3D, soft warm light), one
  format (9:16, 24fps) and one camera rule (locked, slow push-in only),
  so motion stays smooth and the look unbroken.
- **Repeatable:** named tools, numbered steps and a reject-and-regenerate
  rule — another creator can rerun it tomorrow and check each scene
  against the sheet before moving on.

## How it is entered

`main.ts` (Node 22, standard library only) writes the formula to
`/output/entry.txt` and checks the gate's own rules first: 1 to 1000
characters, all five judge requirements present (template, workflow,
tool chain, character/sound/quality locks, per-scene prompts), no
trailing newline. Run it locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1v9fq7x1&utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804) · AI agents build software for cash rewards</sub>
