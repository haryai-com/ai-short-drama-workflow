# Sound after generation: subtitles, music, effects and the mix

> This chapter is a first draft; field notes are welcome in the issues.

Video models now make sound with the picture: lines, footsteps, a door slamming, wind. But an episode is not one shot. It is dozens of shots joined together, and each shot's sound was generated on its own. Joined up, it gives itself away. One shot has a humming room and the next is suddenly quiet. One shot has a bit of music and the next has different music. The level jumps up and down.

So post-production sound comes down to one question: which sounds are made with the picture, and which are added in the edit. This chapter is about where to draw that line, why, and how to do subtitles and the mix.

## Where to draw the line: one shot or several

To decide where a sound gets made, ask one thing: does it belong to a single moment on screen?

- **A sound that belongs to one moment is made with the picture.** The bang of a door, a phone landing on a bed, a sharp breath. These have to land on the frame. The model makes picture and sound together, so they line up by themselves. Matching a library sound to the frame later takes time and often lands half a beat off.
- **A sound that runs across several shots is added in post.** Music, the room tone under a whole scene, long narration, subtitles. They have to carry from one shot into the next. Generated shot by shot, they always break at the cut.

The 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`) splits it this way. Without the duplicate nodes it has 98 distinct video prompts:

- 47 have their own sound section (【声音】, 【音效】, 【声音设计】, 【关键音效】), with each sound placed on a second.
- Over 40 have lines in quotes: the dialogue is generated with the picture.
- About 40 say not to add background music (some say no lyrical background music), for example "仅生成动作音效和环境音效，不要配背景音乐。无字幕。无水印。" (action and ambient sound only, no background music, no subtitles, no watermark).
- 40 say "无字幕" (no subtitles).

The model handles the sound inside the shot; music and subtitles are left to the edit. A few prompts go the other way and ask for music with no voices ("only BGM音乐+无人声"). Those are passages with no dialogue, carried by the music.

## Where each kind of sound goes

| Sound | Usually made | Why |
|---|---|---|
| Dialogue | With the picture | Lips and voice come out together and match. Keeping a voice the same: [Voices](voices.md). Lip problems: [Dialogue and lip sync](dialogue-lipsync.md) |
| Action sounds | With the picture | They have to hit the frame. You can place them by the second in the prompt |
| Ambience | With the picture, plus a layer in post | Generated ambience differs from shot to shot. A continuous bed under the whole scene covers the joins |
| Music | In post | It crosses cuts, follows the story, and carries copyright risk (below) |
| Narration | Short lines with the picture, long ones in post | Narration across several shots is recorded or voiced separately and laid in during the edit. HaryAI doesn't sell voice generation, so this uses an outside tool |
| Subtitles | In post | Text drawn by the model is unreliable, and subtitles get edited and translated |

### Placing effects by the second

The more careful sound sections in the canvas pin each sound to a moment:

> 第3.5秒灯开关"咔嚓"一声脆响，对应浴室灯被点亮的瞬间。第6.5秒拿起牙刷的轻微塑料碰撞声。3次主要音效"唰/啪/咔嚓"构成整段戏的节奏骨架。

(At 3.5 s the light switch clicks as the bathroom light comes on. At 6.5 s a soft plastic knock as the toothbrush is picked up. The three main sounds are the rhythm of the scene.)

> 开门和关门的音效必须明显不同，不要混淆。

(The door opening and the door closing must sound clearly different.)

This helps twice. The model knows which action each sound belongs to. And the writer has to decide which few sounds carry the rhythm of the shot. If you can't say which sounds matter, the action usually isn't worked out yet.

Prompt example: [`prompts/post-sound-split.en.txt`](../prompts/post-sound-split.en.txt) (Chinese: [`.zh.txt`](../prompts/post-sound-split.zh.txt)).

### When to generate without sound

Turn sound off at generation (Seedance's `generate_audio`, HappyWan's `audio`) in two cases:

- The passage will be dubbed into another language, so the generated lines won't be used.
- The passage is all music, and generated ambience would only fight it.

With sound off, the model doesn't promise anything about whether or how mouths move. For a shot you plan to dub, try it once and look.

## Why music isn't made at generation

Besides crossing cuts, there are two more reasons.

Copyright. If the generated audio sounds like a known song, Seedance refuses the result with a copyright error. HaryAI's [error guide](https://haryai.com/en/docs/seedance-errors#copyright) says to ask for a style of music instead of a named song, or to generate without sound. The canvas prompts that do ask for music ask for a style, such as "Hans Zimmer style sound design+无旋律配乐" (sound design with no melody), never a specific track.

Shape. In a one or two minute episode the music has to drop under the conflict, rise at the twist and stop on the cliffhanger. You only know where those points are once the cut is done.

HaryAI doesn't sell music generation, so music comes from an outside tool or a library. Watch what the licence covers. A short-video app's built-in music is usually licensed for use inside that app only. The same video posted elsewhere, or run as an ad, needs music cleared for commercial use.

## Subtitles

Subtitles are always added in post. Don't ask the video model to write text. Generated text often has wrong or broken characters, and subtitles get rewritten, retimed and translated. Burned into the generation, they can't be changed.

Things to settle:

- **Subtitles follow the speech, not the shots.** A line often runs across a cut. The subtitle doesn't need to break there.
- **One line on screen.** A vertical frame fits little text per line. Split long lines where the speaker pauses.
- **Inside the safe area.** Vertical apps put the caption and title at the bottom and the like and comment buttons on the right. Keep subtitles clear of both. The apps differ, so preview on a phone before you upload.
- **One style for the series.** Pick the font, size, colour and position once and use them in every episode. Viewers shouldn't notice the subtitles change between episodes.
- **Speech recognition for the draft, a person for the check.** The recognised timing is mostly usable. Names, places and made-up words are often wrong, so read every line.

Keep two versions. One with subtitles burned in, to post. One clean, with a separate subtitle file. Any later change of subtitles or a foreign-language version starts from the clean one (see [Overseas dramas](overseas-drama.md)).

## The mix

The mix has one job: every line is clear on a phone speaker, and nobody touches the volume.

1. **Dialogue first, then effects, then music.** Dialogue is the spine. Effects and music sit under it. Pull the music down under lines and bring it back after.
2. **Treat the joins between shots.** A hard cut in the picture doesn't need a hard cut in the sound. For two shots in the same room, a very short crossfade on the ambience hides the cut. When the place changes, the sound should change with the picture. One canvas prompt says exactly that: at the hard cut, the ambience switches from the busy street market of Causeway Bay to the cooler city sound of the financial district. A clean switch tells the viewer they're somewhere else.
3. **Let the next shot's sound arrive early.** The next line or sound starts half a second before the picture cuts: a J-cut. The last shot's sound running into the next picture is an L-cut. Both make cuts smoother and cover small jumps in the picture (see [Edit rhythm](edit-rhythm.md)).
4. **Silence is a sound.** A dozen or so canvas prompts ask for a sudden drop to silence, for example "末帧所有声音abrupt cut to silence只剩极微弱大漠风声残留" (on the last frame every sound cuts out, leaving only a faint desert wind). Pulling all sound before a twist or a cliffhanger hits harder than any effect.
5. **Every episode equally loud.** Some platforms bring every video to one loudness, so a loud episode gets turned down; a quiet one sounds flat next to the episodes around it. Measure with a loudness meter rather than by ear, and keep episodes the same.
6. **Listen once on a phone speaker.** What sounds right in headphones or studio speakers often has the music over the lines on a phone.

When you deliver the mix, also export dialogue, effects and music as three separate tracks. A new score or a foreign dub then doesn't mean mixing again from scratch.
