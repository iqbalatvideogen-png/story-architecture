# Story Architecture

> Synthesises research into a central question, narrative arc and beat outline with visual opportunities.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Strategy and research). Version 1.3.1.

Turns verified research into the story of a video before any script is written: one central question, one core message, a chosen narrative arc (mystery, journey, myth-buster, ladder of abstraction, problem to solution, chronology with a twist), 4-6 acts, and a beat outline with timing, the claim ids each beat rests on, the misconception it handles, and a one-sentence visual brief for every beat. Writes story/outline.md with beat ids [B01]... that link script, voice and storyboard. Use when someone says "outline my video", "structure this", "how should I tell this story", "what's the narrative arc", "find the angle", "my research is a pile of facts", "make this less boring", or "plan the beats".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/story-architecture.git ~/.claude/skills/story-architecture
```

Project-only install: clone into `<your-project>/.claude/skills/story-architecture` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `story-architecture` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the story-architecture skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  hash-table-outline.md
references/
  arc-patterns.md
templates/
  outline.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
