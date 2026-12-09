# Anime dramas: the art style and the characters are the brand

Anime dramas (China's 漫剧, AI anime series and motion comics) use the same process as live-action short dramas: script, character sheets, storyboard, first frames, generation, edit. This chapter covers only what differs, based on works whose making has been reported in public. What the reports don't cover, this chapter leaves out.

## How some successful anime dramas were made

| Work | What was reported about how it was made | Source |
|---|---|---|
| 《斩仙台下，我震惊了诸神！》 (2D motion comic, fan fiction on *Journey to the West* and *Investiture of the Gods*) | Over 1 billion plays. Wang Dongmei, vice president of the producer: "AI is only a tool; in the end it has to express human thought." People oversee everything from script to post. The story "draws on the original, with no arbitrary changes or rewrites, to stay compliant" | Reported: [People's Daily Overseas](https://paper.people.com.cn/rmrbhwb/pc/content/202603/23/content_30146543.html) 2026-03-23, [reposted by the NRTA](https://www.nrta.gov.cn/art/2026/3/26/art_3731_72968.html) 2026-03-26 |
| 《明日周一》, 《西游后传》 | 《明日周一》: 50 episodes, 10 people, 45 days. 《西游后传》: 38 days of repeated revision to keep image quality and shot continuity | Reported: same People's Daily Overseas article |
| 《我的古董夫君不可能这么好看》 (2D) | Many scenes switch between nine-heads-tall and chibi versions of the characters, and the switches look natural | Reported: [娱乐资本论 on Tencent News](https://news.qq.com/rain/a/20251224A07CYV00) 2025-12-24 |
| 《小季入室抢劫的爱情》 | The producer said a 3-minute episode costs a little over a thousand yuan to make. The report says labour can be over 35% of the budget, spent on storyboards, keeping characters consistent and syncing sound to picture | Reported: [Sina, reposted by china.com](https://3g.china.com/act/ent/11005281/20260805/49654704.html) 2026-08-05 |
| 《北境行者》 (25 minutes, cyberpunk with Chinese classical looks; not an anime drama, but also stylised) | 6 people, 18 days. An image tool for the scene plates, Nano Banana's editing to lock the characters, Seedance 2.0 for the video | Reported: [Tencent News](https://news.qq.com/rain/a/20260404A03EJA00) 2026-04-04 |

What these reports talk about most isn't the model. It's the human work. Keeping characters consistent takes dedicated labour, and usable shots come from generating again and again and picking. The Sina report puts it plainly: "faces collapsing and lighting going wrong are normal." In an anime drama, most of the effort goes into keeping the show looking like itself.

## Style and characters: make the images first, then the video

Every workflow in these reports makes images before video. 《北境行者》 set the look of its places with an image tool, fixed the characters with image editing, and only then went to the video model. That matches this repo's [character sheets](character-sheets.md) chapter: one sheet per character, attached as a reference to every shot.

Anime adds one more thing to hold: the art style. Line weight, colouring, how eyes are drawn, head-to-body ratio. If any of them shifts, it feels like a different show. The style is held with images, not words:

- **One style frame**, attached to every shot, with the prompt saying it only governs the style.
- **The same words for the style in every prompt.** This is reasoning, not something a report says: if you describe one style in different words, the model has no reason to treat them as one style.
- **Rule out the direction your style drifts in.** The 万物生 canvas (the `sources/neowow-wanwusheng` export in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)) is an example. Reports call it an AI comic drama, but its look is filmic and photoreal: 62 of its 98 distinct video prompts ask for film grain, so what it guards against is sliding into cartoon. 21 prompts say "NOT cartoon" and 11 say "NOT chibi". A flat 2D show guards the opposite way: no 3D rendering, no realistic skin texture. Run a few tests, see which way the model leans, then write the constraint.

《古董夫君》 shows the style can change, as long as it changes on purpose. The switch between tall and chibi is a running device in that show, and viewers know it's the same character in two modes. A style change with no reason is what breaks the spell.

Prompt example: [`prompts/anime-style-lock.en.txt`](../prompts/anime-style-lock.en.txt) (Chinese [`.zh.txt`](../prompts/anime-style-lock.zh.txt)).

## Voices: plain lines and emotional scenes handled apart

The same Sina report describes the practice: "the basic parts can use TTS, but emotional scenes still need real recording." Most lines get synthesised speech with one fixed voice per character. Crying, shouting and other scenes that rest on the voice go to voice actors. HaryAI doesn't sell voice work, so both use outside tools.

The other route is to let the video model generate the sound with the picture, with a voice sample per character as an audio reference. The 万物生 canvas has 23 audio nodes, wired into video nodes with labels such as 「丹眉音色」 ("Danmei's voice") and 「小花音色」 ("Xiaohua's voice"). How to choose and keep voices: [voices](voices.md).

Speech balloons, sound-effect lettering and effect text all go in during post. Don't ask the video model to draw text (see [post: sound and subtitles](post-sound-subtitles.md)).

## Source material and compliance

《斩仙台》 is fan fiction, and its producer presents "no arbitrary changes or rewrites" as part of staying compliant. When you adapt an existing work, settle the limits and the rights before you write. Character designs borrowed from someone else's work may be refused by the platform (see Hongguo's rules in [live-action dramas](live-action-drama.md)).

## What has no public source yet

How many shots per episode are a still with a camera move and how many are video, how known anime-drama teams lock the style (LoRA, reference images), whether their voices are AI or actors: we found no reliable public account. If you have one, add it in the issues.

When choosing a model, how many reference images a shot accepts matters for anime. Limits differ by model and version; see the [model list](https://haryai.com/models.json) and [choosing models](choosing-models.md).
