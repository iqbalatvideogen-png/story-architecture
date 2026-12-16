---
name: story-architecture
description: >-
  Turns verified research into the story of a video before any script is written: one central question,
  one core message, a chosen narrative arc (mystery, journey, myth-buster, ladder of abstraction,
  problem to solution, chronology with a twist), and a beat outline with timing, the claim ids each beat
  rests on, the misconception it handles, and the visual opportunity for every beat. Writes
  story/outline.md with beat ids [B01]... that link script, voice and storyboard. Use when someone says
  "outline my video", "structure this", "how should I tell this story", "what's the narrative arc",
  "find the angle", "my research is a pile of facts", "make this less boring", or "plan the beats".
---

# Story Architecture

Converts a ledger of facts into a story the viewer wants to finish. The output is a beat outline, not
prose: each beat says what the viewer learns, why they keep watching, which evidence supports it, and what
they see. Scriptwriting then fills the beats with words.

## When to use

- Research is done (ideally verified) and needs shape.
- A draft script feels like a list; restructure it.
- A Short must be cut from a long video's story (pick the single strongest beat chain).

## When not to use

- No research yet: `deep-topic-research` (an outline built on memory invites errors).
- Line-level writing, hooks wording, rhythm: `retention-scriptwriting`.
- Shot-by-shot visuals and timing to audio: `storyboard-shot-planning`.

## Inputs

- `research/ledger.md` (verified claims), `review/verification.md` if present, `research/sources.md`
  hand-off summary (strongest facts, surprises, misconception, gap).
- `brief.md`: audience level, goal, length, style skill (affects visual opportunities).
Ask once if the audience level or length is missing.

## Workflow

1. **Find the central question.** Draft 5 candidate questions the viewer would actually ask. Pick the one
   that (a) the evidence can answer, (b) has a surprising answer, (c) fits the audience level. Write it as
   one sentence ending in "?".
2. **Write the core message.** One sentence, ≤ 25 words, that answers the central question. If you cannot
   write it, the research is not done; list what is missing.
3. **Choose an arc** from Method using the selection table. Write one line on why it fits. Offer a second
   arc as an alternative.
4. **List misconceptions** the audience likely holds (from research, comments on analysed videos). For
   each: the wrong model, why it feels right, the evidence against it (claim id), and the beat that fixes it.
5. **Beat outline.** 6–12 beats for a long video (one per 45–90 s), 3–5 for a Short. For each beat fill
   the template row: id, purpose, viewer question at start, what they learn, claim ids, misconception
   handled, open loop (question carried forward), emotional note, visual opportunity, target seconds.
6. **Check the spine.** Read only the "what they learn" column top to bottom. It must read as a complete
   argument. Read only the "open loop" column: each must be closed later.
7. **Visual pass.** For every beat name one visual idea in the language of the chosen style skill
   (object + action + place). Flag beats with no visual idea; they need rework or a cut.
8. **Write** `story/outline.md` from `templates/outline.md`. **Gate (outline):** "Here is the story in
   N beats. Does this order and angle work?" Record the decision in `brief.md`.

## Method

### Arc selection

| Arc | Shape | Pick when | Watch out |
|---|---|---|---|
| Mystery | strange observation → false leads → clue → reveal → implication | the answer is surprising and there is a real puzzle | do not fake suspense; reveal by 70 % of runtime |
| Journey | follow a thing/person through stages (a photon, a packet, a law) | a process with clear stages | each stage must add a new idea, not just a new place |
| Myth-buster | common belief → why it feels true → evidence → better model | strong misconception in the audience | steelman the myth first; never mock the viewer |
| Ladder of abstraction | concrete example → general principle → abstract model → back to concrete | maths, CS, physics, any concept with layers | always return to the concrete at the end |
| Problem → solution | stakes → why it is hard → failed attempts → working solution → cost | engineering, tutorials, product, history of inventions | show failures honestly; the solution has trade-offs |
| Chronology with twist | time order, but open on the end or on a turning point | history, news background, biographies | the twist must be in the evidence, not invented |

### Beat grammar

- Every beat opens with a question in the viewer's head and ends by raising the next one.
- One idea per beat. If a beat needs "and also", split it.
- Concrete before abstract: example, then rule.
- A payoff every 60–90 s: a reveal, a number, a visual surprise, or a callback.
- Put the hardest idea at 40–60 % of runtime, after trust is built and before fatigue.
- Reveal the core answer by 70 % of runtime; spend the rest on implications and the "so what".
- End with a callback to the opening image or question.

### Timing budget (long video, 10 min = 600 s)

| Section | Share | Seconds |
|---|---|---|
| Hook + central question | 5 % | 0–30 |
| Setup (stakes, what the viewer already knows) | 10 % | 30–90 |
| Rising beats (3–5) | 45 % | 90–360 |
| Turn / reveal | 15 % | 360–450 |
| Implications + misconception closure | 20 % | 450–570 |
| Ending callback | 5 % | 570–600 |

Short (45 s): hook 0–3 s, one question 3–8 s, 2–3 beats 8–38 s, reveal 38–43 s, loop line 43–45 s.

### Misconception handling (four steps inside the fixing beat)

1. State the wrong model fairly, in the viewer's words.
2. Show why it seems right (the observation that supports it).
3. Show the evidence that breaks it (claim id; one clear visual).
4. Install the better model and test it on a new example immediately.

### Visual opportunity patterns

| Idea type | Visual opportunity |
|---|---|
| Process | object travels through stages; camera follows |
| Scale | familiar object next to the subject; camera pulls back |
| Comparison | split screen or side-by-side with one variable changed |
| Change over time | timeline scrub, growth or decay animation |
| Hidden structure | cutaway, x-ray, exploded view |
| Cause and effect | domino chain; toggle the cause off and show no effect |
| Abstraction | concrete object morphs into symbol/diagram |
| Location | map zoom from world to place |

Name the style skill's own device when known (e.g. `vox-style` highlighter strip on an
annotated document; `3blue1brown-style` equation morph).

## Quality checklist

- [ ] Central question is one sentence the audience would ask; core message ≤ 25 words answers it.
- [ ] Arc named with a reason; an alternative arc offered.
- [ ] Every beat has claim ids; no beat rests on `unverified` or `false` claims.
- [ ] Every misconception has a fixing beat with the four steps.
- [ ] Every open loop closes later; the ending calls back to the opening.
- [ ] Every beat has a visual opportunity in the chosen style's language.
- [ ] Beat timings sum to the target length (± 10 %).

## Common mistakes

- Chronology by default. Time order is the easiest structure, rarely the best.
- Saving all surprises for the end. Distribute payoffs every 60–90 s.
- A core message that is a topic ("this video is about vaccines") instead of a claim.
- Beats with no new idea, only new facts.
- Mocking a misconception. The viewer who held it leaves.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Cannot write the core message | Research gap: list the missing claim and send it back to `deep-topic-research`. |
| Middle sags (beats 4–7) | Insert a mini-mystery or a misconception fix; cut the weakest beat. |
| Too long for target | Keep the spine (learn column); cut colour beats and merge parallel examples. |
| Two strong angles | Pick by audience goal; save the other as a follow-up video or Short. |
| Verification cut a key fact | Rebuild the arc around what is verified; uncertainty itself can be the story. |

## Works with

Receives from `deep-topic-research` and `source-verification`. Hands off to `retention-scriptwriting`
(beats → narration), `storyboard-shot-planning` (visual opportunities), and the chosen style skill.
`video-explainer` runs the outline gate. Niche playbooks (`math-channel-playbook`,
`cinematic-documentary-playbook`, `ultimate-explainer-playbook`) suggest default arcs.
