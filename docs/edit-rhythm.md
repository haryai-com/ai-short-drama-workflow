# Edit rhythm: cutting generated shots into an episode

A generated clip is not a finished shot. The first second or two may not be moving yet, the end may drag, and an action in the middle may run half a beat slow. Put two clips side by side and the folds of a jacket, the hair or the direction of the light differ a little. The edit does two jobs. It keeps only the usable seconds of each clip. Then it joins them into an episode with no visible seams that people want to keep watching.

The examples here come from the 万物生 canvas; the editing methods are standard shooting and editing craft. The trade-offs, such as when to hide a flaw and when to reshoot, are our judgment.

## Generated length is not used length

In the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`), 50 of the 111 generation nodes are set to 15 seconds, the most common length. A 15-second generation often ends up as several shots in the episode, not one.

The canvas does it two ways:

- **Several shots cut inside one generation.** 32 of the 98 distinct prompts mention hard cuts, many of them cuts inside the clip, written as "镜头1, 镜头2, 镜头3" (shot 1, 2, 3), for example "本段8秒由Seedance在内部处理2个镜头之间的硬切hard cut" (in these 8 seconds Seedance makes the hard cut between two shots itself). Shots from the same generation share faces, light and colour.
- **One continuous take.** 21 prompts ask for a single take, filled by the actors' movement and the camera, and the editor picks the usable part.

How to choose (reasoning):

| | Several shots in one generation | Each shot generated alone |
|---|---|---|
| Consistency between shots | Good, same generation | Held by character sheets or first frames |
| One shot is wrong | Redo the whole clip | Redo that shot only |
| Room in the edit | The model chose the cut points | You choose them |
| Suits | Tight runs of shots in one scene, like a fast exchange of lines or a fight combination | Key shots, close-ups, shots that need several tries |

Either way, generate a little longer than the shot needs, with some slack at both ends, so the edit has room to cut. HaryAI's [AI film page](https://haryai.com/en/ai-film) plans on about three generations for every shot that makes the cut, using only part of each clip. That's the rule of thumb people in the trade quote, not a measured figure.

## Cut the rhythm with the cheap version first

Find rhythm problems before the expensive renders:

1. Rough-cut the whole episode from the storyboard frames or the 480p tries.
2. Watch the rhythm: where it drags, where it rushes, which second the cliffhanger lands on.
3. Once the rhythm is settled, make the finals at the length each shot actually takes in the rough cut.

Now you know before the final how long each shot is, which action it starts on and which it ends on. You don't pay for 15 seconds and use 3. Storyboards: [Storyboard](storyboard.md). The money side: [Cost](cost.md).

## Rhythm is set when you write the prompt

44 canvas prompts mention rhythm, and some give the curve of the whole clip:

> 【画面节奏】紧-急-紧-切-紧-急-切-松。……整段戏的情感曲线在最后3秒完成反转。

(Rhythm: tight, rushed, tight, cut, tight, rushed, cut, loose. The emotional curve flips in the last 3 seconds.)

> 【画面节奏】慢-停-切焦-停-急-停。第9秒到第10秒的1秒空镜+第10到11秒的慢速rack focus+第11到12秒的1秒静止聚焦布袋子=连续3秒的延迟揭示节奏，是这段戏的情绪命门。

(Rhythm: slow, stop, focus pull, stop, rushed, stop. A one-second empty shot, a slow rack focus, then one second held on the cloth bag: three seconds of delayed reveal, the emotional core of the scene.)

Decide where a clip speeds up and where it stops while writing the prompt, and the model gives you material that cuts. The edit then tightens the rhythm within it.

Some editing judgments:

- **Vary shot length.** Equal shots make a flat rhythm. Short, fast cuts where tension rises; a longer shot where the feeling settles.
- **Keep the pauses.** The canvas's "brief silence beat" and "1秒空镜" (a one-second empty shot) are pauses on purpose. Stopping before a twist or a cliffhanger hits harder than pushing on.
- **Watch for slowed action.** 25 canvas prompts say "NOT slow motion", so the author was clearly guarding against slowed action. Slow motion kills a scene. If an action comes out slow, first try cutting out its middle. If that doesn't work, generate again. Don't speed it up in the edit: sped-up movement and voices look and sound wrong.
- **Plan the rhythm per episode.** Get to the conflict early and end on a cliffhanger. Any shot that can go without hurting those two, goes. That's our view; no platform has published data on it.
- **Some hard lines on episode length.** China's NRTA defines a micro-drama as a series with episodes "少于二十分钟" (under twenty minutes) (official: [《微短剧发展管理办法》](https://www.nrta.gov.cn/art/2026/7/31/art_1588_73827.html)). YouTube Shorts run up to 3 minutes (official: [YouTube help](https://support.google.com/youtube/answer/12779649)). Instagram doesn't recommend reels over 3 minutes to new audiences (official: [Instagram help](https://help.instagram.com/2720958398006062)). Douyin is reported to have capped live-action drama episodes at 3 minutes from June 2026, with AI dramas and comic dramas not yet covered (reported: [tvoao](https://www.tvoao.com/a/224298.aspx); the platform's notice not opened). All read 2026-12-10.

## Cut in the middle of an action

The most common cut in editing is also the best cover for AI shots: cut to the next shot while an action is still going. The eye follows the movement and misses small differences in clothes or hair between the two shots.

The canvas writes the idea out:

> 第7秒硬切：丹眉抬手腕瞥了一眼手表的动作匹配剪辑硬切到上环段，硬切瞬间她还在做"瞥手表"这个动作。

(At 7 s, a match cut on Danmei raising her wrist to glance at her watch takes us to Sheung Wan; at the cut she is still glancing at the watch.)

> 这个下床动作进行到一半时画面突然黑屏硬切（动作没拍完，给后续段落留接口）。

(Halfway through getting out of bed, cut hard to black: the action is left unfinished as a hook for the next clip.)

Another is having people leave the frame: "最后3秒丹眉走出画面右侧为下一镜头做剪辑准备" (in the last 3 seconds Danmei walks out of frame right, ready for the cut to the next shot), and "所有人从画面边缘出画+绝不画面中间消失或淡出" (everyone exits at the edge of the frame, never vanishing or fading mid-frame). Once someone has walked out, the next shot can start anywhere. It's the cleanest cut point there is.

Leave cut points while writing the prompt: let an action run past the end of the clip, have people exit at the end, or end on a pose the next shot can pick up. Prompt example: [`prompts/edit-rhythm-cut-points.en.txt`](../prompts/edit-rhythm-cut-points.en.txt) (Chinese: [`.zh.txt`](../prompts/edit-rhythm-cut-points.zh.txt)).

## Hiding drift between shots

Even with character sheets, a colour card or a first frame, two separately generated shots always differ a little (reducing drift at the source: [Continuity](continuity.md)). What's left can be hidden in the edit:

- **Make a bigger jump in shot size.** The same person at nearly the same framing makes every difference obvious, and the cut looks like a jump. From a wide shot to a close-up, nobody compares the two frames.
- **Put another shot in between.** Between two shots that don't quite match, insert a hand close-up, a prop, someone else's reaction or an empty shot of the place. The comparison breaks and the difference stops showing.
- **Use a whip pan.** 7 canvas prompts use a whip pan, for example "whip pan 1秒空间转场至化妆间镜子pov收尾" (a one-second whip pan to the dressing room, ending on the mirror POV). A second of motion blur joins the two spaces and the mismatch hides in the blur.
- **Carry it with sound.** Let the next shot's sound arrive early, or the last shot's sound run on. Attention follows the sound (see [Sound after generation](post-sound-subtitles.md)).
- **Last frame into first frame.** When one continuous action is split over two clips, use the first clip's last frame as the second clip's first frame (Seedance returns it with `return_last_frame`). The frames at the join are the same picture. But a first frame and reference images can't go in one task, so the chained clip can't carry the character sheet: the character rests on that one frame, and each link adds a little error. Chain once or twice, then go back to a fresh first frame made from the sheet, or use the sheet as the reference and cut on the action.

## When to stop hiding and reshoot

You can hide differences people don't look at: the colour of a prop in the background, the folds of clothes in a wide shot, light a little off. You can't hide what people will look at:

- The lead's face changed in a close-up.
- The lips don't match the line.
- The product, a logo or a key prop changed.
- The action's logic broke: the thing was in the right hand, now it's in the left, and that thing is the point of the scene.

For these, hiding costs more time than generating again. Go back to that shot and regenerate, changing the prompt if needed. HappyWan can also edit a video you already have or extend it; see [Video editing](video-editing.md).

## The old rules still apply

Generated shots follow the old rules of shooting. Check them once more in the edit:

- **The 180-degree line.** In a two-person exchange the camera stays on one side of the line between them. Cross it and their left and right swap on screen, and viewers think they moved.
- **Eyelines.** In shot and reverse shot, the looks have to meet: one looks toward the left of frame, the other toward the right.
- **Direction of movement.** Someone running left to right keeps running left to right in the next shot, unless the story has them turn.

For how this works with several people in frame: [Multiple characters](multi-character.md).
