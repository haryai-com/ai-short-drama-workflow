# AI short drama and comic drama workflow with Seedance

How short-drama and comic-drama studios make AI series where the cast stays the same from shot to shot, written up chapter by chapter from real productions and our own tests: the layouts, the prompts, the checks and the mistakes. Every prompt is in `prompts/` as plain text, in English and Chinese.

## The production line

Script → reference images for the cast, places, vehicles, props and palette → storyboard → shots (video) → voice and sound → edit.

## Chapters

1. [Character sheets: the same person in every shot](docs/character-sheets.md) ([中文](docs/character-sheets.zh-CN.md)). The 9:16 four-panel sheet the 100-million-view comic drama 万物生 gives Seedance, sheets for creatures, vehicles, products and a colour card, how to check and fix them panel by panel, and how a video prompt cites each one.

<img src="examples/character-sheet/sheet-four-panel.webp" width="280">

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
