# Live-action dramas: judged against real actors

> This chapter is a first draft; field notes are welcome in the issues.

The big difference between an AI live-action drama (a short drama in a realistic style) and an anime drama is the standard viewers hold it to. Anime viewers know they're watching drawings. Live-action viewers compare, without thinking, to real actors, real rooms and real phone footage. Skin too smooth, a blank stare, an expression too full, a camera too steady for a human hand: any one of these says "AI", and they scroll on.

So most of the work in live action goes into looking real. This chapter covers where it most often gives itself away, why, and how to avoid it in the prompt, the choice of shots and the edit.

## Acting: smaller and more specific

The most common problem is acting that's too full. The model plays "smile", "surprise" or "anger" as the stock screen expression: a toothy grin, eyes wide, every feature straining. Real people rarely look like that, and viewers see it at once.

The 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`) is an anime drama, but what it asks of its realistic passages is telling. Of its 98 distinct video prompts, 11 say "克制" (restrained) and 12 say "不夸张" or "NOT exaggerated". The most specific one reads:

> 瞬间表情变化——眉头皱起，嘴巴微张，肩膀和胸口微微抽紧，是真实人吃了一惊的反应（不是影视剧那种夸张表演，是日常生活里真实的"卧槽"反应）。

(Her face changes at once: brows draw together, mouth opens a little, shoulders and chest tighten slightly. A real person's start of surprise, not screen overacting; the everyday "oh shit" reaction.)

The way it's written is worth copying. It never says "surprised". It says what the body does (brows, mouth, shoulders, chest), then which kind of surprise it is (everyday, not performed). A model acting out movements is easier to control than one acting out an emotion word.

The character-sheet chapter ran into the same thing: ask for "smiling" and you get a toothy laugh, and the skin and neck instantly look fake (see [Character sheets](character-sheets.md)). The rule is the same: small expressions, specific body movements, no big emotion words.

## Camera: as if someone is holding it

Real footage always moves a little, always has a focal length, and its light always comes from somewhere. AI footage often gives itself away by being too perfect: steady as a dolly track, with light from nowhere in particular.

What the canvas does in its realistic passages:

- **Handheld.** 34 prompts ask for it ("手持" in Chinese or "handheld"), for example "固定镜头带极轻微的手持呼吸感（不是机位移动，是手持自然的微小晃动）" (a fixed shot with a very slight handheld breathing; not a camera move, just the natural sway of a hand).
- **A named lens.** "焦段50mm prime lens" and "35mm" come up again and again. The focal length sets the perspective and the background blur. Write it and the picture behaves like a real lens.
- **Light with a source.** "电脑屏幕的冷蓝白光做主光源照亮丹眉的脸" (the cold blue-white light of the computer screen is the key light on Danmei's face), "窗帘缝的微弱晨光在画面边缘" (faint morning light through the gap in the curtains at the edge of frame). Saying where light comes from is far more believable than "cinematic lighting".

More isn't better. Everyday scenes get handheld and natural light; formal or oppressive scenes can use a steady camera. What matters is that every shot has a way of being shot you can name, not a vague "premium look". Writing camera moves: [Camera moves](camera-moves.md).

## Shot sizes: short dramas are about faces

Vertical dramas are watched on phones. The frame is narrow, most shots are close shots and close-ups, and viewers mostly watch faces. For AI live action that has two consequences:

- **Face consistency comes first.** Every character has a sheet, and every shot gets its sheet (see [Character sheets](character-sheets.md)). On HaryAI, real people's photos work as Seedance references, so a real actor's photo can be the base of a sheet. Get that person's consent before using their face.
- **Use two-shots sparingly.** Two people in a vertical frame makes each face small, and two people in one shot are more likely to swap features. Shoot dialogue as shot and reverse shot: one person per shot, cutting back and forth. Several characters: [Multiple characters](multi-character.md).

## Where it gives itself away

| Where | Why | What to do |
|---|---|---|
| Hands and fingers | Extra or fused fingers, odd grips on objects | In shots with complex hand work, frame on the face; where the hands must be seen, generate a separate insert and keep a take where they're right |
| Lips | The longer the line, the more the lips drift | One or two short lines per shot; split long speeches over several shots (see [Dialogue and lip sync](dialogue-lipsync.md)) |
| Text in the picture | Signs, screens and papers often show gibberish | Keep text out of the main subject or in the blurred background; composite text that must be read in post |
| Skin and eyes | Too smooth, too clean, eyes not looking at anything | Write real skin texture and where the eyes look; make the sheet itself look like a real person first |
| Speed | Action tends to come out slowed and floaty | 25 canvas prompts say "NOT slow motion"; write "normal speed" |

Hide what you can in the edit (inserts, a change of shot size) and regenerate what you can't; see [Edit rhythm](edit-rhythm.md).

Prompt example: [`prompts/live-action-realism.en.txt`](../prompts/live-action-realism.en.txt) (Chinese: [`.zh.txt`](../prompts/live-action-realism.zh.txt)).

## Realistic pictures meet moderation more often

Violence, gore, nudity, minors and celebrity likenesses are usually stopped by moderation more readily when the people look real than when they are drawn. If the picture looks like a celebrity, Seedance may refuse it with a copyright error (see HaryAI's [error guide](https://haryai.com/en/docs/seedance-errors#copyright)).

Plan for it in the script. Write fights as action and outcome, not wound detail. Let sensitive moments be suggested by the cut and the sound rather than shown. On HaryAI, Seedance has Unlock versions with fewer content limits, at a higher price; see the price table in the README. What gets refused and how to rewrite: [Failures and moderation](failures-moderation.md).

## What AI live action is good for

AI saves the most expensive part of a real shoot. Keep that in mind and the choice of story follows:

- **Expensive to shoot for real: AI pays off.** Period pieces, fantasy, post-apocalypse, disaster, mansions and yachts, crowds, effects shots. A real shoot needs sets, locations and effects; AI needs a picture of the place.
- **Cheap to shoot for real: AI's edge is small.** Dialogue in an office, a flat or on a street can be shot with a few actors and a phone. Done with AI, viewers compare it to the real thing and the flaws show more.

You can also mix them: dialogue shot for real, spectacle and effects filled in with AI. Real footage can also go to HappyWan to be edited or extended (see [Video editing](video-editing.md)). When mixing, grade the AI shots and the real ones to match, or the joins show at once.

Finally, label AI-generated content as each platform requires (see [Upscaling and delivery](upscale-delivery.md)).
