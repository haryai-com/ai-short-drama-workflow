# Anime dramas: the art style is part of the character

> This chapter is a first draft; field notes are welcome in the issues.

Anime dramas (China's 漫剧 or 动态漫, motion comics, AI anime series) run on the same process as live-action short dramas: script, character sheets, storyboard, first frames, generation, edit. What differs is what the audience looks at and what it forgives. Live-action viewers watch faces and acting, and anything unnatural breaks the spell. Anime viewers watch the art style and the character designs. They accept looser lips and bigger acting, but if the style changes, it feels like a different show.

This chapter covers the judgments where anime differs from live action, and why. The common steps are in the earlier chapters.

## The business shapes the method

Start with how anime dramas are watched. The public sources HaryAI found when building its [anime page](https://haryai.com/en/ai-anime): episodes on Hongguo and Douyin run 1 to 3 minutes, mostly 1 to 2, vertical 9:16, in series of 30 to 80 episodes; a 1 to 2 minute episode has about 8 to 12 shots of 2 to 5 seconds each. The Paper (澎湃新闻) reported that the cost of producing a minute fell several times over during 2025. An analysis on woshipm.com put about 70% of revenue into buying traffic.

Together these mean three things:

- **A series is big, so the assets become a library.** Dozens of episodes and hundreds of shots reuse the same characters and places. Keep the character sheets, the style frame and the colour card in one folder and attach them to every episode. A costume change is made there, once.
- **Cost per episode decides who survives.** Most of the money goes to traffic, so every saving in production is profit. Anime drama, more than live action, rewards deciding which shots really need video.
- **Rhythm is designed per episode.** A hook at the start, a cliffhanger at the end. That's when people decide to watch the next one.

## Not every shot needs video

The old motion-comic method: most shots are a single picture with a slow push in, a pan or a slight drift, under the dialogue. Only action and peak emotion are animated properly. Audiences have long been used to it.

That gives anime a choice live action doesn't have: per shot, a picture or a video.

| Kind of shot | Use | Why |
|---|---|---|
| Dialogue, exposition | One keyframe plus a camera move | People are listening; whether the picture moves hardly matters. It costs one image |
| Emotional close-up (tears, rage, shock) | A short clip, 2 to 4 s | The change in the face is the whole shot |
| Action, fights, chases | Video, often several shots in one generation | Action has to move, and one generation keeps it connected |
| Transitions, empty shots | It depends; often a picture is enough | They're short and nobody studies them |

Across an episode, the shots that need generated video may be only a share of the total. Camera moves over a still can be done in the editor without paying for generation.

## The style is held by references; words only help

In live action, "the same person" comes down to the face. In anime, "the same character" also means the same style: line weight, colouring, how eyes are drawn, head-to-body ratio. If any of these shifts, viewers feel it's a different show.

How to hold the style:

- **One style frame.** Before production, make one picture that stands for the show's look. Attach it to every shot and say in the prompt that it sets the style.
- **The same style words in every prompt.** For example "flat cel shading, thick outlines, low saturation", word for word. "Cel shading" one day and "flat colour" the next reads as two styles to the model.
- **Block the direction it slides.** Every style tends to slide somewhere. The 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`) shows it well. It's an anime drama shot like a film: 62 of its 98 distinct video prompts ask for film grain and 27 for photoreal. To keep the picture from sliding into cartoon, 21 say "NOT cartoon" and 11 say "NOT chibi". If your style is flat 2D, the direction to block is the other way: no 3D render, no realistic skin. Make a few tries, see which way the model drifts, then write that direction into the constraints.
- **No style change inside a scene.** A flashback or a dream can change style, but for the whole scene, and the prompt says so.

Drift in the design itself, like proportions or features, is fixed on the character sheet: see "fix only the panel that's wrong" in [Character sheets](character-sheets.md). The canvas has exactly such an edit: "微调左上角和右上角的图片，修改头身比，让头小一点" (adjust the top-left and top-right panels: change the head-to-body ratio, make the head smaller).

Prompt example: [`prompts/anime-style-lock.en.txt`](../prompts/anime-style-lock.en.txt) (Chinese: [`.zh.txt`](../prompts/anime-style-lock.zh.txt)).

## Sound: anime voices can go in post

In live action the lips have to match exactly; viewers see a miss at once. Animated mouths are simple, and audiences raised on dubbed anime are far more forgiving. So anime has an extra option:

- **Generate with the picture.** Give each character a short voice sample as an audio reference, and the voice holds from the first episode to the last. The canvas has 23 uploaded audio nodes; where they feed video nodes the prompts say "丹眉音色" (Danmei's voice), "小花音色" (Xiaohua's voice), and once "作为萌螃蟹的配音音色锚定" (the voice anchor for the cute crab).
- **Dub in post.** Give each character one fixed voice in your own voice tool and lay the lines in during the edit. HaryAI doesn't sell voices, so this step uses an outside tool. The upside: lines can change at any time without regenerating the picture.

Which one: series with lots of dialogue that may be rewritten are easier with dubbing in post. Shots with few lines, carried by acting and effects, are simpler generated with the picture. Choosing and keeping voices: [Voices](voices.md).

Manga sound words, speech bubbles and effect lettering are always added in post. Don't ask the video model to draw text (see [Sound after generation](post-sound-subtitles.md)).

## Acting can be big, but the same size throughout

Anime acting can go bigger than live action: eyes wide, body thrown back, a frozen scream. The canvas's Shaw Brothers parody asks for exactly that: "樵夫邵氏70年代夸张表演范式——眼睛瞪大张大嘴巴大叫"啊！"" (the woodcutter in 1970s Shaw Brothers overacting: eyes wide, mouth open, a shout). But keep the level the same across the series. Restrained one episode and broad the next reads as a change in the character.

Set the show's acting scale first and write it into every prompt. Where the canvas doesn't want exaggeration, it says so plainly: "NOT exaggerated cute deformation".

## Choosing a model

How many reference images a shot takes matters for anime: the character sheets, the style frame, the colour card and the set all go in together. HaryAI's anime page budgets on HappyWan, which takes up to 50 reference images and makes up to 45 seconds a take, so a whole exchange of lines fits in one shot. Seedance's limits differ by version; see the [model list](https://haryai.com/models.json). More in [Choosing models](choosing-models.md).

One more thing: none of the video models we checked offers a switch called "anime mode". The style is held only by the first frame or the references.
