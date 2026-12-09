# Sound after generation: subtitles, music, effects and the mix

Video models make sound with the picture: lines, footsteps, a door slamming, wind. But an episode is dozens of shots joined together, and each shot's sound was generated on its own. Joined up, it gives itself away. One shot has a humming room and the next is suddenly quiet. One shot has a bit of music and the next has different music. The level jumps up and down.

So post-production sound comes down to one question: which sounds are made with the picture, and which are added in the edit.

## Where to draw the line: one shot or several

- **A sound that belongs to one moment is made with the picture.** The bang of a door, a phone landing on a bed, a sharp breath. These have to land on the frame. The model makes picture and sound together, so they line up by themselves. Matching a library sound later takes time and often lands half a beat off.
- **A sound that runs across several shots is added in post.** Music, the room tone under a whole scene, long narration, subtitles. They have to carry from one shot into the next. Generated shot by shot, they break at every cut.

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
| Music | In post | It crosses cuts, follows the story, and carries copyright risk |
| Narration | Short lines with the picture, long ones in post | Narration across several shots is made as its own track. HaryAI doesn't sell voice generation, so this uses an outside tool |
| Subtitles | In post | Text drawn by the model is unreliable, and subtitles get edited and translated |

### Placing effects by the second

The more careful sound sections in the canvas pin each sound to a moment:

> 第3.5秒灯开关"咔嚓"一声脆响，对应浴室灯被点亮的瞬间。第6.5秒拿起牙刷的轻微塑料碰撞声。3次主要音效"唰/啪/咔嚓"构成整段戏的节奏骨架。

(At 3.5 s the light switch clicks as the bathroom light comes on. At 6.5 s a soft plastic knock as the toothbrush is picked up. The three main sounds are the rhythm of the scene.)

> 开门和关门的音效必须明显不同，不要混淆。

(The door opening and the door closing must sound clearly different.)

Written this way, the model knows which action each sound belongs to, and the writer has to decide which few sounds carry the rhythm. Prompt example: [`prompts/post-sound-split.en.txt`](../prompts/post-sound-split.en.txt) (Chinese: [`.zh.txt`](../prompts/post-sound-split.zh.txt)).

### When to generate without sound

Turn sound off at generation (Seedance's `generate_audio`, HappyWan's `audio`; see [HaryAI's video docs](https://haryai.com/docs/video.md)) in two cases:

- The passage will be dubbed into another language, so the generated lines won't be used.
- The passage is all music, and generated ambience would only fight it.

With sound off, the model doesn't promise anything about whether mouths move. For a shot you plan to dub, try it once first.

## Copyright in music and voices

If the generated audio sounds like a known song, Seedance refuses the result with a copyright error. HaryAI's [error guide](https://haryai.com/en/docs/seedance-errors#copyright) says to ask for a style of music instead of a named song, or to generate without sound. The canvas prompts that ask for music ask for a style, such as "Hans Zimmer style sound design+无旋律配乐" (sound design with no melody), never a specific track.

There's another reason to leave music to post: it has to drop under the conflict, rise at the twist and stop on the cliffhanger, and you only know where those points are once the cut is done. HaryAI doesn't sell music generation, so music comes from an outside tool or a library.

Check what a platform's built-in music is licensed for. TikTok's music terms, for example, say that unless you pick from the Commercial Sounds, music "should only be used for personal, non-commercial purposes" (official: [TikTok music terms](https://www.tiktok.com/legal/page/global/music-terms-eea/en)). The Commercial Music Library is for businesses' content on TikTok (official: [TikTok Commercial Music Library](https://ads.tiktok.com/help/article/commercial-music-library)) and says nothing about other platforms. Ad cuts and versions going to other platforms need music cleared for commercial use. We haven't checked the Chinese platforms' music terms; read them before you use their libraries.

The same goes for voices: don't use a real person's voice without permission. The NRTA micro-drama campaign running from November 2026 names "偷声" (stolen voices) (official: [NRTA](https://www.nrta.gov.cn/art/2026/11/6/art_114_74410.html)).

## Subtitles

Subtitles are always added in post. Don't ask the video model to write text. Generated text often has wrong or broken characters, and subtitles get rewritten, retimed and translated. Burned into the generation, they can't be changed.

- **Subtitles follow the speech, not the shots.** A line often runs across a cut. The subtitle doesn't need to break there.
- **One line on screen.** A vertical frame fits little text per line. Split long lines where the speaker pauses.
- **Inside the safe area.** Vertical apps put the caption at the bottom and the buttons on the right. The only official source we found with numbers is Instagram Reels ads: leave at least 14% at the top, 35% at the bottom and 6% on each side (official: [Meta ads guide](https://www.facebook.com/business/ads-guide/update/video/instagram-reels), read 2026-12-10). TikTok's ad safe zone depends on the size and caption length and comes only as downloadable templates (official: [TikTok video ad specs](https://ads.tiktok.com/help/article/video-ads-specifications)). We found no official numbers for Douyin, Kuaishou, WeChat Channels, Xiaohongshu or Shorts. Where there are none, preview on a phone before you upload.
- **One style for the series.** Pick the font, size, colour and position once and use them in every episode. China's group standard T/CEAP 1—2025 gives a reference: dialogue subtitles 5% of the picture height (±1%), centred, white, in a plain Chinese typeface (黑体, 楷体 or 宋体), at least 2 frames between two subtitles, and the same font, size and colour throughout (8.2.6.4; the standard: [PDF](https://www.tvoao.com/userfiles/files/%E3%80%8A%E5%BE%AE%E7%9F%AD%E5%89%A7%E5%88%9B%E4%BD%9C%E7%94%9F%E4%BA%A7%E5%8F%8A%E5%86%85%E5%AE%B9%E5%AE%A1%E6%A0%B8%E6%8A%80%E6%9C%AF%E8%A7%84%E8%8C%83%E3%80%8B.pdf)). It's a voluntary group standard, not a platform rule.
- **Speech recognition for the draft, a person for the check.** Names, places and made-up words are often wrong, so read every line.

Keep two versions. One with subtitles burned in, to post. One clean, with a separate subtitle file, for any later change of subtitles or a foreign-language version (see [Overseas dramas](overseas-drama.md)). SRT is the most widely accepted file. YouTube takes .srt, .vtt, .ttml and a dozen more, but for SRT "No style info (markup) is recognized" (official: [YouTube help](https://support.google.com/youtube/answer/2734698)). If the style matters, post the burned-in version.

## The mix

The mix has one job: every line is clear on a phone speaker, and nobody touches the volume. What follows is common editing practice, not any platform's rule.

1. **Dialogue first, then effects, then music.** Pull the music down under lines and bring it back after.
2. **Treat the joins between shots.** For two shots in the same room, a very short crossfade on the ambience hides the cut. When the place changes, the sound changes with the picture. One canvas prompt says exactly that: at the hard cut, the ambience switches from the busy street market of Causeway Bay to the cooler city sound of the financial district.
3. **Let the next shot's sound arrive early.** The next sound starts before the picture cuts: a J-cut. The last shot's sound running into the next picture is an L-cut. Both make cuts smoother and cover small jumps in the picture (see [Edit rhythm](edit-rhythm.md)).
4. **Silence is a sound.** A dozen or so canvas prompts ask for a sudden drop to silence, for example "末帧所有声音abrupt cut to silence只剩极微弱大漠风声残留" (on the last frame every sound cuts out, leaving only a faint desert wind). Pulling all sound before a twist or a cliffhanger hits harder than adding an effect.
5. **Every episode equally loud.** We found no official statement of whether or to what level the platforms normalise loudness. The only figures we found are in the same group standard: an average loudness target of -24 LKFS, ±2 LU, true peak no higher than -2 dBTP, sampled at 48 or 96 kHz (8.2.3.1). Whatever target you pick, measure with a loudness meter and keep every episode the same, rather than judging by ear.
6. **Listen once on a phone speaker.** What sounds right in headphones often has the music over the lines on a phone.

When you deliver, also export dialogue, effects and music as three separate tracks, so a new score or a foreign dub doesn't mean mixing again from scratch. YouTube recommends AAC-LC audio at 48 kHz, stereo at 384 kbps (official: [YouTube recommended upload encoding](https://support.google.com/youtube/answer/1722171)); other platform specs are in [Upscaling and delivery](upscale-delivery.md).
