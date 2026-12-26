---
name: cinematic-documentary-playbook
description: "Niche playbook for cinematic history, culture, mystery and biography documentaries on YouTube (faceless or hosted, 15-60 min, plus trailers and Shorts): positioning, audience levels, content pillars, evergreen and anniversary topic methods, archival research (national archives, Library of Congress, Europeana, Internet Archive, Wikimedia Commons, scholarly books and journals, oral histories), rights clearance, reconstruction labelling, a multi-act documentary structure with tempo maps, mood and music direction, and routing to noir dossier, 3D reconstruction, war-map, paper-cutout and AI-video styles. Use when the user says \"cinematic documentary\", \"history documentary\", \"LEMMiNO-style\", \"mystery documentary\", \"biography video\", \"faceless documentary channel\", \"documentary trailer\", \"reconstruct this event\". Composes sibling skills."
---

# Cinematic Documentary Playbook

A niche system for long-form documentaries that feel like films and hold up as history. It plans the channel, sets archival and rights standards, structures acts and tempo, directs mood, and routes each sequence to the sibling style that renders it.

## When to use

- Planning a documentary channel or a season of episodes.
- One documentary (history, culture, biography, unsolved mystery, disaster, business saga) or its trailer.
- Deciding when to use archival material, reconstruction, maps or illustration, and how to label each.

## When not to use

- A live news story: `global-news-playbook`.
- Science-led space films: `space-astronomy-playbook`.
- Comedic history: `oversimplified-style` directly.
- You already know the look and just need scenes: go to the style skill (e.g. `lemmino-noir-style`).

## Inputs

Ask once, batched:

1. Goal: channel plan, season, single film or trailer; subject if known.
2. Length and format: Short (45-60 s), feature (15-30 min), long feature (30-60 min), multi-part.
3. Tone: mystery-noir, epic, intimate-essay, reverent, investigative.
4. Material: archival use allowed? budget for licensed footage? reconstruction approach (3D, illustration, AI video)?
5. Voice: own voice or ElevenLabs with direction; host on camera or faceless. Aspect(s).

## Workflow

1. **Position** (channel plans): archetype, ladder, pillars; `channel-niche-strategy`. Gate: positioning approved.
2. **Season plan.** `templates/series-plan.md`. Gate: season approved.
3. **Subject and question.** The film's dramatic question in one sentence ("How did a city of 300,000 vanish from the records in a decade?"). `topic-discovery` for scoring. Gate: topic approved.
4. **Archival research.** `deep-topic-research` with the sources table; build `research/sources.md` (annotated bibliography) and an archive log (`references/archival-research.md`). Every claim with source and confidence; contested points listed. `source-verification`. Gate: research direction approved.
5. **Structure.** Act structure and tempo map below with `story-architecture`. Mark each sequence ARCHIVE / RECONSTRUCTION / MAP / ILLUSTRATION / INTERVIEW. Gate: outline approved.
6. **Script.** `retention-scriptwriting` in documentary voice: concrete, sensory, restrained. Gate: script approved.
7. **Voice sample.** `voiceover-direction`; 25 s from the cold open. Gate: voice sample approved.
8. **Look + sample.** Route sequences with the table; produce a 10-20 s sample of the cold open. Define a mood board and LUT. Gate: style + sample approved.
9. **Rights clearance.** Every archival item licensed, public domain or justified; logged in `review/credits.md`. Gate: rights list approved before final edit.
10. **Build.** `storyboard-shot-planning`, `camera-direction-cinematics`, scene skills. Gate: first full act approved.
11. **Finish.** `sound-design-mix` (score, room tone, silence), `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit` (chapters per act, sources, reconstruction disclaimer).

## Method

### Channel positioning

| Archetype | Promise | Signature |
| --- | --- | --- |
| The Archive Detective | "Mysteries and forgotten events, rebuilt from the documents" | Noir dossier look, measured narration, 25-45 min |
| The Epic Chronicle | "Great events told at the scale they deserve" | Maps, 3D reconstruction, orchestral score, multi-part |
| The Human Essay | "One life or one place, intimately" | Paper-cut or archival collage, quiet pacing, 15-25 min |

### Audience ladder

D0 casual viewers: orientation every act (who, where, when). D1 history fans: richer context, names, sources on screen. D2 enthusiasts: historiography, competing interpretations, primary documents quoted. Choose one per film and keep it.

### Content pillars

1. Unsolved and strange events. 2. Rise and fall (cities, empires, companies). 3. Lives (biographies of known and overlooked people). 4. Disasters and their causes. 5. Engineering and building feats in history. 6. Cultural objects (a song, a painting, a game) and their stories.

### Evergreen series ideas

1. Lost cities: why settlements are abandoned (one city per episode).
2. Shipwrecks and what their cargo reveals about trade.
3. The making of a historic map and the errors it spread.
4. Industrial disasters and the safety rules they created.
5. Forgotten inventors whose work was credited to others (only where sources support it).
6. A year in one city: daily life reconstructed from records.
7. Famous hoaxes and how they were exposed.
8. The history of a single everyday object (salt, the clock, the shipping container).
9. Expeditions that failed and why.
10. Buildings that outlived their empires.
11. Codes and ciphers in history.
12. Migrations told through one family's documents (with permission).

### Finding timely topics

1. Anniversaries (25/50/100 years), newly declassified or digitised archives, archaeological finds published in journals, museum exhibitions, court releases of old records.
2. Ask: is there a dramatic question, a visual world, and enough sources for 20+ minutes?
3. A new find is framed by what the published study says, not by press headlines.

### Research sources

| Source | Good for | Caution |
| --- | --- | --- |
| National archives (e.g. US NARA, UK National Archives, other national archives) | Government records, photos, film | Rights vary; many US federal works are public domain |
| Library of Congress, national libraries | Photos, maps, newspapers (e.g. Chronicling America) | Check each item's rights statement |
| Europeana, Digital Public Library of America | Aggregated cultural heritage with rights labels | Rights labels per item |
| Internet Archive (incl. Prelinger collection) | Public-domain film, books, audio | Verify public-domain status yourself |
| Wikimedia Commons | Images with licences | Licence and attribution per file; some uploads are mislabelled |
| Museum open-access programmes | High-resolution artworks and objects | Credit line requirements |
| Scholarly books, JSTOR, journals | Interpretation, context, citations | Prefer recent scholarship; note debates |
| Oral histories and interviews | Lived experience | Consent; memory is evidence, not fact |
| Commercial archives (news film libraries, photo agencies) | Iconic footage | Licensed, budget, territory and term limits |

Procedures: `references/archival-research.md`.

### Structure: acts and tempo

| Act | Share | Purpose | Tempo |
| --- | --- | --- | --- |
| Cold open | 3-5 % | A charged moment in medias res; the question | Slow build, then a cut to black or title |
| Act I: World | 15-20 % | Place, time, people, stakes | Medium; establishing maps and wides |
| Act II: Complication | 25-30 % | Events escalate; evidence accumulates | Faster cutting, rising score |
| Act III: Turn | 15-20 % | Revelation, disaster or decision | Peak intensity, then silence |
| Act IV: Aftermath and meaning | 15-20 % | Consequences, interpretations, what remains | Slow, reflective |
| Coda | 3-5 % | Return to the opening image with new meaning | Very slow; music resolves |

Tempo map rules: average shot length 4-7 s in Acts I/IV, 2.5-4 s in Act II peaks; one 3-6 s silence before or after the turn; chapter title cards 2.5 s; return to a recurring visual motif every 6-10 min.

### Mood and sound direction

- Pick one mood per act from: dread, wonder, grief, tension, resolve. Write it in the shot list.
- Score: sparse motifs, low strings or synth pads under narration at -9 dB ducking; room tone under archive stills (never total digital silence except intentional beats).
- Archival audio authentic and credited; recreated sound labelled in credits.

### Openers, acts and pacing in this niche

Every film follows docs/ART-DIRECTION.md: the idea is on screen within 3.5 s (never a title card or greeting first), 4-6 acts each with its own camera position and light, a one-sentence visual brief per beat ("The viewer sees [object] do [action] in [place], revealing [idea]"), one main phrase or number per beat, a focus change every 3.5-5 s (Shorts 1-2 s), and burned-in captions in their own band (16:9 y 860-988; 9:16 y 1500-1700).

| Opener | Documentary example (hypothetical) | Build in |
| --- | --- | --- |
| Cold open | The harbour lights going out one by one on the last night, then "Forty years earlier..." | `lemmino-noir-style` or `history-3d-reconstruction-style` |
| Single detail (myth redaction) | The official report's line about "weather", struck through; the log-book entry stamped above | `lemmino-noir-style` evidence board |
| Chokepoint zoom | Whole coastline, then a dive into the one channel every ship had to pass | `kings-and-generals-war-map-style` or `johnny-harris-style` |

- The cold open's first frame is already the charged moment; the film title comes after it (2.5 s, over picture), never first.
- Light by act: Act I daylight or archive warmth, Act II dusk with harder contrast, Act III night or a single spotlight, Act IV overcast, Coda returns to the opening light changed.
- Chapter cards sit over a moving image (a slow push on the next act's first location), not on black.

### Style routing

| Sequence type | Primary | Combine with |
| --- | --- | --- |
| Mystery, investigation, evidence | `lemmino-noir-style` | `fern-style` for spatial reconstruction |
| Places and buildings of the past | `history-3d-reconstruction-style` | `camera-direction-cinematics` |
| Campaigns, movements, borders over time | `kings-and-generals-war-map-style` | `johnny-harris-style` for modern overlays |
| Intimate lives, essays, folk stories | `ted-ed-paper-cutout-style` | archival collage via `vox-style` |
| Business sagas, rise and fall | `lemmino-noir-style` | `visual-capitalist-data-style` |
| Myths and legends inside a history film | `mythology-storybook-style` | `ted-ed-paper-cutout-style` |
| Moments with no visual record (weather, crowds, action) | `ai-video-model-prompting` | always labelled "dramatised reconstruction" |
| Trailers and Shorts | `kinetic-typography-style` | strongest 3 shots from the film |

Default documentary identity: base `#101010`, paper `#EAE6DD`, archive sepia `#8C6E4B`, evidence red `#A6372C` (one mark per frame), cold shadow `#24303A`, subtitle text `#F2EFE8`; serif titles 64-96 px, sans captions 28-34 px; film grain 3-5 %, vignette 12-18 %.

### Accuracy and ethics rules

1. **Label reconstructions**: any dramatisation, 3D reconstruction, AI-generated or illustrated moment carries "Reconstruction" / "Dramatisation" / "Illustration" on first appearance in a sequence and a note in the description.
2. **No fabricated archive**: never age-grade generated footage or photos to look archival. Never invent documents, letters or quotes.
3. **Quotes**: verbatim from a cited source; translations credited; voice-acted quotes labelled "voiced by".
4. **Contested history**: present major interpretations with their proponents; separate evidence from speculation in narration ("the records show" vs "one theory is").
5. **Victims and descendants**: dignity first; no gratuitous imagery of death; consider living relatives; avoid sensational titles on tragedies.
6. **Rights**: every third-party item logged with licence; fair-use reliance documented with reasoning.
7. **Colourisation and restoration**: disclose ("colourised", "restored"); never alter content.

## Quality checklist

- [ ] Idea on screen within 3.5 s with one of the openers above; 4-6 acts with their own camera and light; every beat has a visual brief and passes the two-second no-text test; captions clear of focal objects.
- [ ] Dramatic question stated by the end of the cold open.
- [ ] Every sequence tagged ARCHIVE / RECONSTRUCTION / MAP / ILLUSTRATION / INTERVIEW; reconstructions labelled on screen.
- [ ] Every archival item has a rights entry in `review/credits.md`.
- [ ] Quotes verbatim and sourced; contested points framed as such.
- [ ] Tempo map followed; at least one intentional silence near the turn.
- [ ] Recurring motif returns in the coda.
- [ ] Chapters match acts; description lists sources and disclaimers.
- [ ] No graphic imagery of victims; titles not sensationalised.

## Common mistakes

- Wall-to-wall narration with no room for images and music.
- Using a famous photo from a different event or year because it "looks right".
- Unlabelled AI footage that viewers will take as real.
- Ending on a summary instead of an image.
- One mood for the whole film; flat tempo.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Not enough archival images | Use maps, documents, places as they are today (own footage or licensed), and labelled reconstruction. |
| Rights too expensive | Swap for public-domain equivalents; describe instead of show; reconstruct. |
| Sources contradict | Present both with sources; choose a narrative frame that admits uncertainty. |
| Middle act drags | Add a sub-question or a ticking clock; cut a sub-plot; shorten shots. |
| Viewers think reconstructions are real | Make labels larger and earlier; vary the visual treatment from archive. |

## Works with

- Strategy and research: `channel-niche-strategy`, `topic-discovery`, `deep-topic-research`, `source-verification`, `story-architecture`.
- Writing and voice: `retention-scriptwriting`, `voiceover-direction`.
- Visuals: `lemmino-noir-style`, `history-3d-reconstruction-style`, `fern-style`, `kings-and-generals-war-map-style`, `johnny-harris-style`, `ted-ed-paper-cutout-style`, `mythology-storybook-style`, `vox-style`, `visual-capitalist-data-style`, `ai-video-model-prompting`, `camera-direction-cinematics`, `storyboard-shot-planning`, `kinetic-typography-style`.
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Files: `references/archival-research.md`, `templates/series-plan.md`, `templates/tempo-map.md`, `examples/abandoned-harbour-documentary.md`.
