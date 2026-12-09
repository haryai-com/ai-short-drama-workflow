# Appendix: the 万物生 canvas

Many chapters in this repo quote numbers and prompts from the 万物生 (Wan Wu Sheng) canvas. This appendix says what that material is, where it came from, what it looks like as a whole, and which chapter covers each of the habits it shows. Every number below is our own count from the exported `canvas-prompt-graph.json`.

## What it is and where it came from

万物生 is an AI comic drama (漫剧) with over 100 million views, made on a canvas on the Neowow platform. Character pictures, sets, colour cards, storyboards, video generations and upscales are all nodes on the canvas, and a line between two nodes means "this picture went into that shot".

The canvas wasn't published by the makers, and we didn't export it. The GitHub user Phantomlau3674 visited the work's page in July 2026 and turned the canvas into a research export, in the `sources/neowow-wanwusheng` folder of [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench). It has three files:

- `video-prompts.md`: the full text of the 111 video nodes that have a prompt.
- `image-prompts.md`: the full text of 81 image generation and image edit prompts.
- `canvas-prompt-graph.json`: 362 nodes and 533 edges, with each node's settings and position on the canvas.

The export keeps only prompts, generation settings and edges. Accounts, task ids and every media link were removed, so you can't see a single picture or clip, or tell which takes made the final cut. The rights in the prompts stay with the original authors, and the export grants no licence. This repo quotes short lines only; read the full text in the export repo.

## Nodes and edges

| Nodes | Count | Of which |
|---|---|---|
| Image | 180 | 81 generated or edited with a prompt, 78 uploaded, 16 frame grabs from video, 2 crops, 1 each of multi-angle, panorama and upscale |
| Video | 148 | 111 generated with a prompt, 31 upscales, 6 uploads |
| Audio | 23 | all uploaded sound |
| Group | 11 | 10 to 41 nodes each |

Of the 533 edges, 319 take an image into a video, 120 an image into an image, 41 audio into a video, 36 a video into a video (almost all sent to upscaling), 16 a video into an image (frame grabs), and 1 audio into an image.

All 148 video nodes are set to Seedance 2.0. The settings of the 111 generation nodes:

- Length: 50 at 15 seconds, 16 at 10, 11 at 9, 9 at 12, and the other 25 between 4 and 14.
- Resolution: 56 at 1080p, 46 at 720p, 9 at 480p.
- Aspect ratio: 105 at 16:9, 4 at 21:9, 2 at 4:3. None vertical.
- Prompts: 13 are repeat submissions of the same text, leaving 98 distinct. They average about 2,700 characters; the longest has 7,404, the shortest is the single sentence "根据九宫格生成视频。" (make a video from the nine-panel grid). 101 name their references in the text with `@[asset id]`, and a node takes at most 9 inputs.

If you recount, note that each video node in the JSON has two sets of settings. `aspectRatio`, `duration` and `resolution` read 16:9, 4 s and 480p on nearly every node and look like defaults. `universalAspectRatio`, `universalDuration` and `universalResolution` match what the prompts say (the one titled "14秒幽灵追逐戏", a 14-second ghost chase, is set to 14 s), so the numbers above use those.

The canvas holds more than one thread. The main one is a run of episode 1 segments in which a ship in the desert is hunted by sand raiders. There are also scenes of the actress Danmei (丹眉) on a Hong Kong set and in a dressing room, a Shaw Brothers martial-arts film within the film, and a few groups of tests (video from a nine-panel grid of stills, a girl carrying a giant sword through a fantasy city).

## How assets flow into shots

The main path on the canvas: make the design sheets and colour cards, fix them panel by panel, then feed them with a storyboard into a video node. Finished clips go to upscaling, frames are grabbed from the upscaled clips, and those frames make the next picture or the next clip.

The 81 image prompts, sorted by our reading of each prompt (the export's own category labels differ, so these numbers are approximate):

| Asset | Prompts | Fed straight into video nodes | Chapter |
|---|---|---|---|
| Character sheets (9:16 four-panel, 3:4 full body) | 10 | 6, into 26 video nodes | [Character sheets](character-sheets.md) |
| Creature, vehicle and weapon sheets (16:9 multi-panel) | 6 | 4, into 26 video nodes | [Sets, props and palette](sets-props-palette.md) |
| Colour cards (one per segment, mostly 13 colours) | 9 | all 9, into 29 video nodes; 38 video prompts mention the colour card | [Sets, props and palette](sets-props-palette.md) |
| Storyboard work (pencil boards, stick-figure boards, a top-down blocking plan, black-and-white stills) | 22 | 5, into 6 video nodes | [Storyboard](storyboard.md) |
| Keyframes and single stills | 5 | 1 | [Storyboard](storyboard.md) |
| Edits: one change to an existing picture | 22 | 14: 9 are vertical character sheets fixed panel by panel, the rest frame grabs and sets cleaned of people or flaws | [Character sheets](character-sheets.md) |
| Posters and character introduction pages | 7 | 0 | |

Two kinds of input aren't among those 81. Of the 78 uploaded images, 64 go straight into 74 video nodes; going by how the prompts use them, they include the ship's deck and characters. Of the 23 uploaded audio clips, 20 are used, feeding 27 video nodes as character voices and narration (see [Voices](voices.md)).

Upscaling and frame grabs: the 31 upscale nodes take 27 generated clips and 6 uploaded videos, and 28 of them are set to 1080p at 60 fps. Of the 16 frame grabs, 10 come from upscaled clips (see [Upscaling and delivery](upscale-delivery.md)).

## Habits the canvas shows

### One visual-anchor line per reference image

33 video prompts say "视觉锚定" (visual anchor) and 47 say "锚定" (anchor). Each reference gets a line saying what it is, which parts are rendered exactly as in the picture, and what differs in this segment:

> @[…] 作为飞船甲板的视觉锚定+长方形船体侧面/木质甲板/铜青绿机改色调严格按此图渲染+本段船甲板局部画面。

(@[…] is the visual anchor for the ship's deck: rectangular hull side, wooden deck, bronze-green retrofit colours rendered exactly as in this picture; this segment shows part of the deck.)

How to write them: [Character sheets](character-sheets.md); splitting them across several characters: [Multiple characters](multi-character.md).

### NOT lists aimed at specific failures

35 prompts list what to avoid item by item with a capital NOT, and 55 say "不要" (don't) or "禁止" (forbidden); 59 do one or the other. The lists block specific problems, not vague words like "low quality, deformed":

> NOT slow motion+NOT speed ramping+NOT居中构图+无字幕+无水印。

(not slow motion, not speed ramping, not a centred composition, no subtitles, no watermark.)

Which failure each item targets: [Shot prompts](shot-prompts.md).

### No subtitles

36 prompts say "无字幕" (no subtitles) and 29 say "无水印" (no watermark). Video models burn the lines into the picture, so subtitles and sound words always go in afterwards: [Dialogue and lip sync](dialogue-lipsync.md), [Sound after generation](post-sound-subtitles.md).

### Fix only the panel that's wrong

9 image edit prompts name the panels to change and leave the rest alone:

> 修正图片。左上角和右上角的图片应当可见黑红色外套的衣领。黑色丝袜应当有些许破损。

(Fix the picture. The top-left and top-right panels should show the collar of the black and red coat. The black stockings should be a little torn.)

Sometimes the same edit went to two image models, one take each, and the better one was kept. See [Character sheets](character-sheets.md).

### Write the next segment's opening while writing this one

19 prompts write the end frame (尾帧 or 末帧), 22 write the first frame, and a dozen or so more say things like "承接前段" (carrying on from the last segment) or "为下一段留无缝接口" (leave a seamless join for the next segment). The closing picture is fixed in the current segment, and the next segment starts from it:

> 【尾帧锚定——下一段首帧】第14秒画面定格在镜子pov视角丹眉戏服疲惫盘腿仰倒靠椅背看不清脸的状态+前景符纸布袋虚焦+重庆森林调性的化妆间作为下一段首帧。

(End-frame anchor, the next segment's first frame: at 14 s the picture holds on the mirror's point of view, Danmei in costume, exhausted, cross-legged and leaning back in the chair with her face unreadable, the talisman bag soft in the foreground, a Chungking Express dressing room as the next segment's first frame.)

The next segment's prompt then says "作为首帧锚定+衔接前段尾帧的纯白沙暴遮罩状态" (the first-frame anchor, joining the previous segment's end frame in the pure white sandstorm). The canvas gives that frame as a reference image and writes "as the first frame" in the text. On HaryAI's API a first frame and reference images can't go in the same task; how to choose between them is in [Storyboard](storyboard.md), and starting from the previous clip's last frame with `return_last_frame` is in [Continuity](continuity.md).

## Keep in mind when reading it

- **Words only, no pictures.** You can't see the results or tell which takes made the final cut. The canvas keeps repeat submissions, alternatives and tests, so these numbers describe the canvas, not the finished episode.
- **Don't copy the `@[asset id]` tokens.** They point to assets on the original canvas. Use your own pictures and say in the prompt what each one is for.
- **Models change.** The whole work used Seedance 2.0. Newer versions have different limits on length and reference images; see the [model list](https://haryai.com/models.json).
- **Tracing a node.** Search `video-prompts.md` for a keyword ("一镜到底", "首帧", "whip pan" and so on); each entry's heading ends in the node id. Search the JSON for that id: edges in `edges` whose `target` is the id are its inputs, and those whose `source` is the id are where it went.
