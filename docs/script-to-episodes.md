# From story to episodes: cutting a short-drama script into pieces a model can make

A normal short-drama script is written for actors and a camera crew, and a scene can run as long as it needs. An AI short-drama script also goes to a video model, which makes one short piece at a time: up to 15 seconds on Seedance 2.0, up to 30 on 2.5 (check each version in the [model list](https://haryai.com/models.json)). At the other end is the viewer. Vertical short dramas and comic dramas (漫剧) play in a feed, and a viewer who isn't hooked in the first seconds swipes away.

So two things shape how you cut a script: the viewer's thumb and the model's clip length. This chapter covers how to cut a story into episodes, segments and shots under both, and how to judge each level.

## Four levels: series, episode, segment, shot

In the 万物生 canvas ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`), episode 1 is numbered in segments (段), from segment 1 to segment 10, with the later ones split again into 9A, 9B and 10A to 10F. Most segments have their own colour card, the action scenes their own storyboard, and each segment ends in one video node. Inside a segment there are shots, joined by hard cuts made within the same generation.

| Level | What it is | What sets its length |
|---|---|---|
| Series | the whole drama | the story |
| Episode | what a viewer watches in one go | the platform and its viewers |
| Segment | one generation, one video file | how long the model can make in one go |
| Shot | one camera position in a segment, hard cuts between shots | what the picture has to tell or make the viewer feel |

The segment is the level AI production adds, and the one that deserves the most thought. Inside one generation, the light, the colours, the faces and the flow of motion all come out of the same run, so they match for free. Across two generations, every one of those has to be bought back with reference images, a colour card and first frames. So put segment breaks where things change anyway: a new place, a new time, new light, a new cast. Keep one dramatic beat per segment, such as "the lieutenant dives in from the sky" or "the hero fires back". When a segment fails, you redo that one beat.

The canvas has 111 video nodes with a prompt, and 50 of them are set to 15 seconds, the most Seedance 2.0 makes in one go: the makers filled each generation. There are exceptions. The storyboard for segment 9B reads "18 SECONDS / 4 PANELS", longer than one 2.0 generation, so a segment like that has to be made in two generations or on a model that makes longer clips. When you cut a script, check that every segment fits the model you'll use.

## How long an episode is, and how many segments

How long an episode runs depends on the platform and the drama. Once you've set it, work backwards. A 90-second episode in 15-second segments is 6 segments; in 10-second segments, 9. That's the fewest generations an episode takes, before retakes (for cost, see the price table in the README).

With the number of segments settled, write a segment list before any prompt. The titles the 万物生 canvas gives its segments already read like one:

> 段2 (Jiang Liu fumbling on deck + the cute crab jumps at the camera, heard before it's seen) … a 9-second single take + Jiang Liu, the crab and the ship's wheel in the foreground + the desert sunset carried over from segment 1

One line holds what happens, how long it runs, single take or cuts, who's in front, and which place and light carry over from which segment. Which reference images to make, and which colours segments can share, are read off that line later.

## The first seconds: show that something is wrong

A viewer in a feed hasn't decided to watch yet. The first seconds answer one question: what's going on here. So the first picture is usually not a wide shot that sets the scene. It's the conflict, a danger, or something the viewer wants explained. The setting can wait until they've stayed.

The 万物生 canvas has two moves for this:

- **Sound first.** In segment 5, the lieutenant's entrance, the first storyboard panel is labelled "SFX: bird scream", and the video prompt opens with a shrill mechanical bird scream "先声夺人", heard before the lieutenant is more than a fingernail-sized speck. The viewer hears the threat before they see it. While the picture is still small and unclear, the sound already holds them.
- **Something comes at the camera.** The note for segment 2 has the crab jump at the camera as it enters. People react fastest to things coming at them.

How to check an opening: take the first three seconds on their own. Watch them muted, then listen without looking. If either pass tells someone who doesn't know the story that something is about to happen, the opening works.

Every video in 万物生 is horizontal. A vertical frame is narrow, and the same wide shot is smaller and harder to read on a phone, so vertical dramas usually open closer on a face or the object that matters. That is reasoning from how vertical framing works; the canvas has no vertical examples.

## The ending: stop on the turn, not on the result

An episode should end by opening a question, not by closing one. Viewers tap the next episode to get the answer.

The 万物生 canvas plans this even between segments. The production notes on the storyboard for segment 9B say:

> Next segment hook: After ship collapses in Panel 7, the dust slowly settles to reveal the new tactical situation — protagonists trapped inside a downed ship surrounded by sand hunters and the chieftain. Segment 10 begins with this reveal.

The ship falls, and the cut comes before the dust settles. What the settled dust shows is the next segment's opening. The end of an episode works the same way, with a bigger question.

Common places to stop:

- **Before the reveal.** Like the dust above: who is behind the door, what the letter says. Cut a moment before it's shown.
- **The threat has arrived and the character doesn't know.** In shot 4 of segment 5, the hero has dived head first into a storage crate, and the prompt has the lieutenant's dive scream growing louder in the background "暗示副手即将到达" (the lieutenant is about to arrive), while the hero in the crate has no idea. When the viewer knows more than the character, they get tense.
- **Before the decision.** The character faces a choice; the next episode shows which way they went.

The test: cut at the moment of the turn, not after the character has reacted. The reaction opens the next episode, which is exactly what the first seconds need. Another prompt on the canvas, a bedroom scene, applies the same idea to a single shot: "下床动作必须只完成一半就硬切，不要拍完整" (cut when she's only halfway out of bed, don't show all of it). Cut before an action finishes and the viewer carries it on in their head.

## How many shots a minute

There's no fixed number. How long a shot runs depends on what the viewer must read or feel in it: once a piece of information is read, cut; until a feeling has landed, hold.

The canvas storyboards mark each shot's seconds, so you can see the rule at work:

| Segment | Shots and seconds | Why |
|---|---|---|
| 5, the lieutenant's entrance, 15 s | aerial 2 s, over-the-shoulder dive 3 s, low-angle wings opening 4 s, hero diving into a crate 3 s, landing 3 s | one thing per shot; the wings opening is the high point and gets the longest |
| 6, the counterattack, 15 s (storyboard) | cannon 4 s, bullet time 5 s, the lieutenant yelling 2 s, transformation and pose 4 s | a yell is one piece of information; 2 seconds is enough |
| 9B, pulling the ship down, 18 s | 4 shots, two of them about 6 s each | the notes say the audience must feel sustained strain and the ship's weight: "rushing the collapse defeats the purpose" |

In the same drama a 15-second segment can be a single take or five cuts, and a late test on the canvas writes nine shots into 15 seconds, one to two seconds each. Per minute that ranges from 4 shots to more than 30, and the difference is all content:

- **Dialogue**: roughly one line per shot, cutting between speakers. A vertical frame is narrow and two people side by side crowd it, so vertical dramas cut between single shots more than horizontal ones do.
- **Action**: cut at every change of direction or force, in the middle of the movement.
- **Emotion and weight**: hold, don't cut.

In practice, write the beats first and then give them seconds. List what happens in the segment, one beat per line. Give each beat the time it takes to read and say whether the viewer should linger. Add them up. If the total is longer than the segment, cut beats, not seconds. Shave every shot and the viewer sees none of them properly.

There's a production reason too. The more shots in one generation, the more things have to come out right at once, and if one shot is wrong the whole segment is redone. For segments with many shots, check the pacing first in a cheap low-resolution try; see [choosing models](choosing-models.md) and [cost](cost.md).

## What the next step gets

Each segment becomes one line, with at least:

- the segment number and its beat, in one sentence
- its length, and whether it's a single take or has cuts
- the place, the time and the light, and whether they're the same as the segment before
- every person, creature, vehicle and prop in it, each with its own reference image: see [character sheets](character-sheets.md) and [sets, props and the colour card](sets-props-palette.md)
- the shot list: shot size, camera position, action, lines and sound; see [storyboard](storyboard.md)
- the way in and the way out: which picture of the previous segment it picks up from, which picture it ends on, how the next one joins

The last item is the one people forget. One prompt on the canvas spells it out: "最后3秒丹眉走出画面右侧为下一镜头做剪辑准备" (in the last 3 seconds she walks out of frame on the right, ready for the next cut). Decide how segments join when you cut the script, and you won't find out in the edit that two of them don't.

A prompt that has a chat model cut a script in this format: [`prompts/script-to-episodes-breakdown.en.txt`](../prompts/script-to-episodes-breakdown.en.txt) (Chinese: [`.zh.txt`](../prompts/script-to-episodes-breakdown.zh.txt)). What it gives you is a first draft; go through the beats and seconds segment by segment with the points above.
