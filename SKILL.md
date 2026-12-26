---
name: story-architecture
description: "Turns verified research into the story of a video before any script is written: one central question, one core message, a chosen narrative arc (mystery, journey, myth-buster, ladder of abstraction, problem to solution, chronology with a twist), 4-6 acts, and a beat outline with timing, the claim ids each beat rests on, the misconception it handles, and a one-sentence visual brief for every beat. Writes story/outline.md with beat ids [B01]... that link script, voice and storyboard. Use when someone says \"outline my video\", \"structure this\", \"how should I tell this story\", \"what's the narrative arc\", \"find the angle\", \"my research is a pile of facts\", \"make this less boring\", or \"plan the beats\"."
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
7. **Group beats into 4-6 acts** (hook, setup, mechanism, turn, payoff, out; see Method). Give each act
   its own camera position or move and its own light or mood (daylight, dusk, spotlight, night), and name
   the transition into the next act (match cut, push through, whip, wipe; not a fade by default).
8. **Visual brief pass.** For every beat write one sentence: *"The viewer sees [object] do [action] in
   [place], revealing [idea]."* Use the chosen style skill's own devices. If you cannot fill all four
   slots, the beat is a text card: redesign it around a physical or spatial metaphor (Method table
   "Abstract idea to structure") or cut it. Then run the two-second no-text test in your head: with all
   words hidden, would the picture still carry the idea? Mark each beat pass/fail.
9. **Write** `story/outline.md` from `templates/outline.md`. **Gate (outline):** "Here is the story in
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

### Acts, not slides (4-6 acts)

| Act | Job | Typical beats | Share (10 min) | Camera / light idea |
|---|---|---|---|---|
| 1 Hook | the idea in 3.5 s, the central question | B01-B02 | 5 % | closest framing, highest contrast; one of the six openers below |
| 2 Setup | stakes, what the viewer already knows | B03-B04 | 10-15 % | wide establishing view, neutral daylight |
| 3 Mechanism | how it works, one layer per beat | B05-B08 | 35-45 % | follow the moving thing; camera travels with it |
| 4 Turn | the surprise, the misconception breaks | B09 | 10-15 % | change of light (dusk, spotlight) or a hard push-in |
| 5 Payoff | answer the central question in one line | B10-B11 | 15 % | pull out to show the whole system at once |
| 6 Out | callback to the opening image, one next step | B12 | 5 % | return to the act-1 framing, changed |

Merge acts 4 and 5, or 5 and 6, for 4-5 acts in shorter videos. A Short has 3 acts at most (hook, turn,
payoff). Each act boundary is a re-hook point for `retention-scriptwriting`.

Opener pictures for act 1 (ART-DIRECTION.md §5): paradox (two facts side by side that cannot both be
true), divergence (two lines start together, then split), myth redaction (belief struck through, truth
stamped above), scale shock (familiar object, then pull out to something enormous), chokepoint zoom
(whole map, then dive to the one narrow place), cold open (the most dramatic moment, then back to the
start). Never open on a title card or a greeting.

### One-sentence visual brief per beat

Write it as: *"The viewer sees **[object]** do **[action]** in **[place]**, revealing **[idea]**."*

| Weak (fails) | Strong (passes) |
|---|---|
| "Title: Why reservoirs matter, with three bullet points." | "The viewer sees a reservoir drain to a cracked floor in one summer, revealing how little buffer a city has." |
| "Chart of rising rents." | "The viewer sees a rent line climb past a salary line that has gone flat, revealing the year the gap opened." |
| "Explain the hash function." | "The viewer sees a name drop into a machine and land in drawer 7 every time, revealing that the same input always maps to the same place." |

Type budget per beat: one main phrase or number on screen, plus at most one short supporting line.
Note the main phrase in the outline so the script and storyboard agree on it.

### Abstract idea to structure

| Idea | Visual structure |
|---|---|
| cause → effect, pipeline | nodes with travelling packets along the edges |
| before vs after, A vs B | split screen or opposing bars in two accent colours |
| growth or crash over time | line reveal with a moving tip label |
| geography, supply chain | map, pins, route arcs, zoom to the chokepoint |
| layers of a system | exploded stack, isometric or 3D |
| software workflow | window chrome with typed commands and a cursor zoom |
| probability, compounding | seeded dot simulation sorting into buckets |
| size, quantity | line-up with a familiar reference object and a scale bar |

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
- [ ] Beats are grouped into 4-6 acts (3 for a Short); each act has its own camera position or move, a light or mood note, and a named transition.
- [ ] Every beat has a one-sentence visual brief with all four slots filled (object, action, place, idea) in the chosen style's language, and passes the two-second no-text test.
- [ ] Act 1 uses one of the six openers and lands the idea within 3.5 s; no title card.
- [ ] Each beat names its one main on-screen phrase or number.
- [ ] Beat timings sum to the target length (± 10 %).

## Common mistakes

- Chronology by default. Time order is the easiest structure, rarely the best.
- Saving all surprises for the end. Distribute payoffs every 60–90 s.
- A core message that is a topic ("this video is about vaccines") instead of a claim.
- Beats with no new idea, only new facts.
- Mocking a misconception. The viewer who held it leaves.
- Visual briefs that are slide titles ("Graph of X"). If the brief has no object doing an action, the scene will be a slideshow.
- One lighting mood for the whole film. Change light or mood at the turn.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Cannot write the core message | Research gap: list the missing claim and send it back to `deep-topic-research`. |
| Middle sags (beats 4–7) | Insert a mini-mystery or a misconception fix; cut the weakest beat. |
| Too long for target | Keep the spine (learn column); cut colour beats and merge parallel examples. |
| Two strong angles | Pick by audience goal; save the other as a follow-up video or Short. |
| Beat fails the visual brief | Pick its idea type in "Abstract idea to structure"; if none fits, fold its words into the neighbouring beat. |
| Verification cut a key fact | Rebuild the arc around what is verified; uncertainty itself can be the story. |

## Works with

Receives from `deep-topic-research` and `source-verification`. Hands off to `retention-scriptwriting`
(beats → narration), `storyboard-shot-planning` (visual opportunities), and the chosen style skill.
`video-explainer` runs the outline gate. Niche playbooks (`math-channel-playbook`,
`cinematic-documentary-playbook`, `ultimate-explainer-playbook`) suggest default arcs.
