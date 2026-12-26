# Cinematic Documentary Playbook

> Niche system for cinematic history/culture documentaries: archival research, reconstruction, mood and pacing.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Niche playbooks). Version 1.3.1.

Niche playbook for cinematic history, culture, mystery and biography documentaries on YouTube (faceless or hosted, 15-60 min, plus trailers and Shorts): positioning, audience levels, content pillars, evergreen and anniversary topic methods, archival research (national archives, Library of Congress, Europeana, Internet Archive, Wikimedia Commons, scholarly books and journals, oral histories), rights clearance, reconstruction labelling, a multi-act documentary structure with tempo maps, mood and music direction, and routing to noir dossier, 3D reconstruction, war-map, paper-cutout and AI-video styles. Use when the user says "cinematic documentary", "history documentary", "LEMMiNO-style", "mystery documentary", "biography video", "faceless documentary channel", "documentary trailer", "reconstruct this event". Composes sibling skills.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/cinematic-documentary-playbook.git ~/.claude/skills/cinematic-documentary-playbook
```

Project-only install: clone into `<your-project>/.claude/skills/cinematic-documentary-playbook` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `cinematic-documentary-playbook` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the cinematic-documentary-playbook skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  abandoned-harbour-documentary.md
references/
  archival-research.md
templates/
  series-plan.md
  tempo-map.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
