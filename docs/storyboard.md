# Storyboard: from script to shot list and storyboard frames

Once [the script is cut](script-to-episodes.md), each segment knows what happens in it and how many shots it has. The storyboard answers the next question: where is the camera for each shot, where in the frame do people stand, and which way do they move.

Written in words, that's easy to leave vague. "Shot from the side": which side? "The hero in the foreground": how much of the frame? The video model picks for you, and its pick may not match the shot before. A picture isn't vague in that way. But a picture brings its own problem: draw people in a storyboard and they have faces, clothes and a style, and those compete with the character sheets to tell the model what the person looks like.

This chapter covers how to get from the script to a shot list, why the storyboards on the 万物生 canvas are drawn the way they are, and what the storyboard, the character sheet and the first frame each control.

## The shot list first, then the drawing

A storyboard is the shot list drawn out; the shot list is the source. One row per shot:

| Shot | Seconds | Size | Camera and lens | Picture: who is where, doing what | Sound and lines | Joins |
|---|---|---|---|---|---|---|
| 1 | 2 | extreme wide | aerial from the stratosphere, 24mm | a tiny dark speck starts to dive; below, the fleeing ship and its pursuers | mechanical bird scream | picks up the chase from the segment before |
| 2 | 3 | over the shoulder | about 1 m behind the lieutenant, 50mm | her shoulder and wing edge in the foreground, the ship growing in the depth of the frame | wind tear, war cry | |
| … | | | | | | |

On the 万物生 canvas ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`), the strip under each storyboard panel holds exactly these columns:

> PANEL 2 · OTS DIVE / 50mm / 3s / SFX: wind tear, war cry

Shot size, lens, seconds, sound, one panel per line. With the table there's something to draw; once drawn, each shot's description in the video prompt comes from the same table (see [shot prompts](shot-prompts.md)).

Check three things before drawing:

- **The seconds add up to the segment's length**, and that length fits what the model makes in one go.
- **Directions stay consistent.** The storyboard for segment 9B writes this into its rules: the ship runs into the depth of the frame, the pull on the rope runs the opposite way along the same line, and "Cameras stay on one consistent side of this action axis". That's the 180-degree rule: keep every camera on one side of the line of action, and viewers don't lose track of who is moving which way.
- **The ends join.** Which picture of the previous segment the first panel picks up from, and where the last one stops. The production notes for 9B say segment 9A ends with the chieftain charging forward and 9B opens with him already beside the female hunter's skiff: "No establishing shot needed".

## The five-panel storyboard in 万物生: camera positions, no faces

Segment 5 of episode 1 (the lieutenant's entrance) uses a five-panel storyboard, which its prompt titles an "abstract storyboard, 1x5 vertical". Every choice in how it's drawn has a purpose:

- **Five panels in one column, each 16:9.** The prompt opens with its purpose: make sure every panel's composition has the same ratio as the final video. If the panel's ratio differs from the clip, the composition drawn in it gets cropped or stretched.
- **People as stick figures, with no faces, clothes or accessories.** Objects as shapes: the ship a rectangle, the sail a triangle, a crate a box.
- **Pencil grey and red arrows only.** Red arrows mark camera moves and the direction of action; everything else is grey. The prompt gives the reason itself: "a planning document for composition only, not a visual reference for final rendering".
- **A strip under each panel**: shot number, size, lens, seconds, sound effects.

In the video prompt it goes in with the character sheets and the colour card, and its line reads:

> 作为整段构图与镜头空间关系的故事板锚定+5个镜头依次按故事板的5个panel构图执行+但故事板仅是构图参考绝对不参考其铅笔素描美学+最终视频是写实摄影质感不是storyboard sketch。

(The storyboard anchors the composition and spatial layout of the whole segment; the five shots follow its five panels in order; but it is a composition reference only, never its pencil-sketch look; the final video is photographic, not a storyboard sketch.)

Segment 8 uses the same kind of five-panel board. Each shot's heading in its prompt says to follow the composition of panel N, and a separate rule at the end bans the pencil texture, the grey marker, the off-white paper and the red arrows from appearing in the video.

### Why it's drawn this way

A video model reads a reference image whole, and may use anything in it. If the storyboard has people with faces and clothes, the same character has two sources: the sheet says they look like this, the storyboard says like that. When two images disagree, the character drifts.

So the canvas strips out everything in the storyboard that could clash with another image: no faces, no clothes, no colour, no style. What's left is the one thing no other image gives: the composition, meaning the camera position, the shot size, where people are in the frame and which way they move. Each image controls one thing:

| Image | Controls only |
|---|---|
| Character sheet | what this person looks like |
| Place image | what this place looks like |
| Colour card | colour and light |
| Storyboard | camera position, blocking, the order of shots |

It's the same idea as the face-free body panel in chapter 1: an image holds only what it's responsible for, so changing it doesn't disturb anything else.

Even so, the model may pick up the pencil look, so the prompt says plainly to take the composition and not the style, and bans the sketch texture in its constraints. The rougher the storyboard, the smaller that risk. The canvas asks for boards that are "intentionally rough and abstract", and we'd guess this is part of why.

### What it costs

The storyboards for segments 5 and 6 have no reference images feeding them on the canvas; they're made from text alone. They only need positions and poses right, not likenesses. An image costs far less than a video take (see the price table in the README), so settling the camera positions on paper first is cheaper than rerolling them in video.

For a vertical drama, draw each panel 9:16. The canvas has no vertical examples, but the reasoning is the same: the panels follow the ratio of the final video.

Prompt: [`prompts/storyboard-sketch.en.txt`](../prompts/storyboard-sketch.en.txt). The line that cites the storyboard in the video prompt: [`prompts/storyboard-anchor-line.en.txt`](../prompts/storyboard-anchor-line.en.txt).

## Our example: Lin stops and turns on the man following her

A 6-second, three-shot vertical scene: a man has followed Lin all the way, and she finally stops and turns to face him. He is only ever seen from behind. The shot list first:

Line of action: in every shot the man is on the left of frame and Lin on the right, so every camera stays on his side.

| # | Seconds | Shot size | Camera and lens | In frame | Sound | Cut |
|---|---|---|---|---|---|---|
| 1 | 0–2 | Wide | Eye level, low over the man's right shoulder, 35mm | His blurred back in the left foreground; down the wet street on the right, Lin runs away from camera, slows, stops and turns to face him | Rain, footsteps slowing to a stop | Picks up the chase |
| 2 | 2–4 | Close-up | Eye level, in front of Lin, 85mm | Lin's face and shoulders, rain running down, breathing hard, her look going from scared to fixed as she stares frame-left at him (off-screen) | Rain, her breath | Cut on her turn |
| 3 | 4–6 | Medium over-the-shoulder | Eye level, behind the man's right shoulder, 50mm | His back fills the left third; Lin on the right, a few steps away, takes one step toward him, chin up. He doesn't move or turn. Ends on the stand-off | Rain, one footstep | Ends on the stand-off |

Then the board, drawn from the list ([prompt](../prompts/storyboard-lin-confrontation.en.txt)):

<img src="../examples/storyboard/lin-confrontation-storyboard.webp" width="700">

Worth noting:

- **Vertical panels go side by side.** The clip is 9:16, so each panel is too. Three tall panels stacked would be taller than any ratio an image model makes; side by side they make one 16:9 image. Only landscape panels stack.
- **No faces, only positions and poses.** In panels 1 and 3 the dark shape in front is the man's back; Lin is a stick figure, and her look comes from the character sheet.
- **Red arrows mark only movement**: her stop and turn in panel 1, her step toward him in panel 3.
- **One label per panel**: shot, size, lens, seconds. That's why the board was made with an image model good at legible text, at 1K: the drawing is meant to be rough.

The video prompt is written from the shot list, with one line at the top for the board ([full prompt](../prompts/storyboard-lin-video.en.txt)):

> Image 2 is the storyboard: follow its 3 panels in order for the camera position, shot size and where each person stands, one panel per shot, and take nothing else from it, not its pencil look, paper, grey, red arrows or labels.

We didn't shoot this clip. A storyboard earns its keep before filming: cameras, positions and cuts settled on one cheap image cost less than re-rolling camera positions in video. How to check the clip once shot is in the last section of this chapter.

## The other storyboards on the canvas, and what each was for

By the export repo's classification the 万物生 canvas has 9 storyboard images, and only three are wired into video nodes, all stick-figure boards: five panels for segments 5 and 8, four for segment 6. The others are worth a look for what they show a storyboard can and can't do:

- **One storyboard in the final style as the only reference.** The two test segments at the start of the canvas each get a single 8- or 10-panel storyboard already drawn in the finished style, and the prompt calls it the "visual DNA": the characters, costumes, setting, palette and lighting. Here the storyboard is the look of the clip, and it decides the people, the style and the colours. That fits when the storyboard is already drawn and its style is the style you want. The price is that character consistency rests entirely on that one image, with no character sheet behind it.
- **21:9 sheets with a shooting plan.** Some boards add a top-down "shooting plan" cell, marking each camera position and the 180-degree line, plus a cell of production notes. None of them is wired to a video node. They're for the maker: a way to think through camera positions and pacing, then write the result into the shot list and the prompts.
- **Late tests: a nine-frame grid of film stills.** A 3×3 grid of black-and-white film stills, recoloured to the colour card, and then a prompt that says only "根据九宫格生成视频" (make a video from the nine-frame grid). The canvas keeps the prompts, not the results, and doesn't show whether the final cut used them, so all we can say is that someone tried it.

One more detail. The four-panel storyboard for segment 6 is wired to a video node, but that node's final prompt describes two shots in 8 seconds and no longer mentions the storyboard. The plan changed, and the storyboard should have changed with it or come out. The export doesn't show whether it was still sent to the model. When you work, stop passing an image the prompt no longer uses: a reference the prompt doesn't name can still be seen.

## Storyboard, character sheet and first frame

These three are easy to mix up. They control different things and go to the model in different ways:

| | Controls | How the model gets it | Does it show what people look like |
|---|---|---|---|
| Character sheet | who | a reference image, in every shot | yes, that's its whole job |
| Storyboard | camera position, blocking, the order of shots | a reference image, marked as composition only | no, on purpose |
| First frame (keyframe) | everything in the segment's opening picture: composition, people, light, colour | the video's first frame | yes, exactly as the final clip |

The first frame is what the other two produce. Segment 3 of episode 1 on the canvas has two keyframes: "keyframe B", the opening frame, a 24mm shot from just above the sand looking up, and "keyframe C", the closing frame, a 50mm medium close-up. Each is made from five images: the chieftain's character sheet, the design sheets of his mechanical saiga and the sand skiff, the hero's ship and the colour card. A keyframe, then, takes the sheets and the colour card and draws the finished opening picture from the camera position the shot list set. The video prompt then requires the opening of the clip to follow that first frame exactly.

When to use a first frame and when a storyboard:

- **A first frame** fixes the opening picture completely. It suits single takes that need a precise composition, and segments that must join the previous one without a seam (the previous segment's last frame becomes this one's first; see [continuity](continuity.md)). It only covers the opening. If the segment has cuts, the shots after the first are beyond its reach.
- **A storyboard** sets the camera positions and order for every shot in the segment, without fixing any one picture. It suits action segments with several cuts.

Two rules:

- **Like a character sheet, a storyboard never goes in the first-frame slot.** The first frame is the clip's opening picture; put a stick-figure board there and the clip starts as a sketch.
- **A first frame and reference images don't go in one task.** On HaryAI's API, a first frame (`first_frame`) and reference images (`reference_image`) are two ways of giving a model images, and a task uses one or the other: the HaryAI plugin works that way, and HappyWan's documentation says plainly that they don't mix. The canvas does it another way: it passes the keyframe as one of the reference images, says "作为首帧" (as the first frame) in the prompt, and keeps the character sheets alongside. The opening then comes out close to the keyframe, but not pixel for pixel. Which way to go depends on whether this segment can less afford an inexact opening or a drifting character.

## Checking the clip against the board

When the clip is back, go through it panel by panel:

- Is each shot's camera position and size right, and do the cuts fall where they should?
- Has a direction flipped (the camera crossed the line)?
- Has anything from the storyboard leaked into the picture: sketch lines, paper colour, red arrows, panel borders?

If one shot is wrong, describe that shot's camera more precisely in the prompt: the lens, the camera height, the distance, the direction. Don't redraw the whole board for one shot. The canvas prompts are layered this way: one panel on the board, and in the prompt, words like "相机位于副手身后约1米+50mm prime lens" (the camera about 1 metre behind the lieutenant, 50mm prime). The picture gives the direction; the words add the detail.
