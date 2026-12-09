# AI short drama and comic drama workflow with Seedance

How short-drama and comic-drama studios make AI series where the cast stays the same from shot to shot, written up chapter by chapter from real productions and our own tests: the layouts, the prompts, the checks and the mistakes. Every prompt is in `prompts/` as plain text, in English and Chinese.

## The production line

Script → reference images for the cast, places, vehicles, props and palette → storyboard → shots (video) → voice and sound → edit.

## Chapters

### Pre-production

1. [From story to episodes: cutting a short-drama script into pieces a model can make](docs/script-to-episodes.md)
2. [Character sheets: the same person in every shot](docs/character-sheets.md)
3. [Sets, props and the colour card: the same world in every shot](docs/sets-props-palette.md)
4. [Voices: one fixed voice per character](docs/voices.md)
5. [Storyboard: from script to shot list and storyboard frames](docs/storyboard.md)

### Shooting

6. [Shot prompts: what goes in a video prompt, and in what order](docs/shot-prompts.md)
7. [Several characters in one shot: keeping them apart](docs/multi-character.md)
8. [Camera moves: what each one is for](docs/camera-moves.md)
9. [Action: breaking a move into contact, force and result](docs/action.md)
10. [Dialogue and lip-sync](docs/dialogue-lipsync.md)
11. [Reference video: shoot it like that clip](docs/reference-video.md)
12. [Continuity: joining one shot to the next](docs/continuity.md)
13. [Editing and extending video: change one thing in a shot, or carry it on](docs/video-editing.md)

### Post-production

14. [Sound after generation: subtitles, music, effects and the mix](docs/post-sound-subtitles.md) (first draft)
15. [Upscaling and delivery: frame shape, resolution and platform specs](docs/upscale-delivery.md) (first draft)
16. [Edit rhythm: cutting generated shots into an episode](docs/edit-rhythm.md) (first draft)

### Models, cost and failures

17. [Choosing models: which video model gets which shot](docs/choosing-models.md)
18. [Cost: where a short drama's budget goes, and where to save](docs/cost.md)
19. [Failures and moderation: why a task fails and what to do](docs/failures-moderation.md)

### By genre

20. [Anime dramas: the art style is part of the character](docs/anime-drama.md) (first draft)
21. [Live-action dramas: judged against real actors](docs/live-action-drama.md) (first draft)
22. [Overseas dramas: dubbing, subtitles and localisation](docs/overseas-drama.md) (first draft)
23. [Story-driven product ads: a small story in a few seconds](docs/ugc-ads-drama.md) (first draft)

### Appendices

24. [Appendix: the 万物生 canvas](docs/wanwusheng-canvas.md)
25. [Appendix: glossary (Chinese and English)](docs/glossary.md) (first draft)

For a Chinese edition of each chapter, see [README.zh-CN.md](README.zh-CN.md).

<img src="examples/character-sheet/sheet-four-panel.webp" width="280">

## Real tests

Every clip below was made on HaryAI with the cheapest settings that show the point (mostly 480p, 5 seconds), from Lin's character sheet:

| Clip | What it shows | Chapter |
|---|---|---|
| [Lin says a line](examples/clips/lin-speaks-reference-audio.mp4) | a line recorded first with a voice tool and passed as reference audio, said word for word | [Dialogue and lip-sync](docs/dialogue-lipsync.md) |
| [Lin runs, draft](examples/clips/lin-runs-draft-480p.mp4) | a Seedance 2.5 draft with its last frame returned | [Cost](docs/cost.md) |
| [Lin on a platform](examples/clips/lin-platform-reference-video.mp4) | the camera move copied from our own clip, nothing else | [Reference video](docs/reference-video.md) |
| [Lin stops and looks back](examples/clips/lin-continues-from-last-frame.mp4) | joined on the last frame: seamless, but the face drifts without the sheet | [Continuity](docs/continuity.md) |

## What it costs

Prices on [HaryAI](https://haryai.com/en?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow), the model store for builders, AI filmmakers and dreamers, against the official price:

| | HaryAI | Official |
|---|---|---|
| A character sheet (Seedream 5.5, 2K, from one photo) | $0.034 | $0.043 |
| Seedance 2.5, 720p, per second | $0.203 | $0.231 |
| Seedance 2.5 Flash, 720p, per second | $0.133 | $0.151 |

## Let an agent do it

The [HaryAI plugin](https://github.com/haryai-com/plugins) for Claude Code, Codex and other agents follows these chapters: it makes the sheets, checks them panel by panel and writes the shots' prompts. In Claude Code:

```
claude plugin marketplace add haryai-com/plugins
claude plugin install haryai@haryai
```

Then: "Make a character sheet of the lead from this photo, we'll film her with Seedance." More on the [character sheet page](https://haryai.com/en/ai-character-sheet?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow).

## License

MIT. The example images were made for this repo.
