# Upscaling and delivery: frame shape, resolution and platform specs

> This chapter is a first draft; field notes are welcome in the issues.

Where the episode will play decides its frame shape, its resolution and whether it needs upscaling. These look like the last step, but they have to be settled before you generate anything. The shape is fixed at generation and can hardly be changed later. Pick the wrong resolution and you either overpay or end up with something an upscale can't save.

This chapter works back from the platform to the shape and resolution, covers when upscaling helps and what it can't fix, and lists what to check before delivery.

## The shape first: vertical or horizontal

| Where it plays | Shape | Usual upload size |
|---|---|---|
| Short-drama apps, TikTok, Reels, Shorts, Douyin | 9:16 vertical | 1080×1920 |
| YouTube in landscape, Bilibili, TV and computer screens | 16:9 horizontal | 1920×1080, higher for film work |

Decide the shape before generating, because cropping later costs a lot. Cropping a 16:9 frame to 9:16 keeps about a third of the width. A 1080p horizontal frame gives you 608×1080, smaller than a 720p vertical clip generated as vertical (720×1280). Cropping vertical to horizontal is the same: a third of the height is left. People get cut in half and the composition falls apart.

In the 万物生 canvas, 105 of the 111 generation nodes are 16:9, 4 are 21:9 and 2 are 4:3. None is vertical. It was shot as a widescreen film: many prompts say "anamorphic widescreen 16:9", and the framing, the depth and where people stand are all designed for a wide frame. A vertical version of work like that means reframing every shot. Cropping can't do it.

If you need both shapes:

- **Pick a main shape and shoot for it.** Most of the budget goes there.
- **Make only the key shots in the other shape.** The few shots used in trailers and clips get new first frames in the other shape, made from the same character sheets, and are generated again.
- **If you must crop, put the subject in the centre from the start.** Write "subject centred, space on both sides" so the crop doesn't cut anyone. This gives up good wide framing, so it only suits work where the picture matters less.

## Then the resolution: low for tries, the use decides the final

Pick resolution by use, not as high as possible. Price goes by seconds and resolution; see the price table in the README.

- **Tries at 480p.** Framing, action and timing all show at 480p. Seedance 2.5 also has Draft mode: a 480p draft first, then the one you pick turns straight into the 1080p final with the same prompt and references (see [HaryAI's video docs](https://haryai.com/docs/video.md)).
- **720p is usually enough for a vertical short drama.** It's watched upright on a phone and the app compresses it again. HaryAI's [short drama page](https://haryai.com/en/ai-short-drama) budgets the final at 720p; the money saved goes further on tries and retakes.
- **1080p for horizontal, big screens, or anything going to 4K.** An upscale is only as good as its source. The cleaner the source, the more believable the result.

Of the canvas's 111 generation nodes, 56 are 1080p, 46 are 720p and 9 are 480p. It's widescreen film work, so most shots went straight to 1080p.

## Upscaling: when, and what it fixes

HaryAI doesn't sell upscaling today, so this step uses an outside tool: an open model on your own GPU, or a paid online service.

### What upscaling can and can't do

- **It can** take 720p to 1080p or 1080p to 4K and sharpen detail. Many tools also interpolate frames, raising the frame rate to 60fps for smoother motion.
- **It can't** fix a face that changed, an extra finger or a different jacket. It draws the existing picture in more detail, so mistakes get enlarged too.
- **It can add new problems.** The upscaler invents detail, and the invented detail isn't always what was there. Check faces, skin and product text against the character sheet again after upscaling. If the invented detail changes from frame to frame, the picture flickers.

### How the canvas used it

The 万物生 canvas has 31 upscale nodes; 28 are set to "视频高清 · 专业版 · 1080p · 60fps" (HD, pro, 1080p, 60fps). Their sources: 18 come from 1080p generations, 10 from 720p generations and 6 from uploaded videos. So 720p shots were raised to 1080p, and 1080p shots were upscaled and interpolated to 60fps.

One more use is worth noting. In 10 places the canvas grabs a frame from an upscaled clip and feeds that frame into the next image or video. As a first frame, a sharp frame works better than a soft one: a model starting from a clean first frame holds the rest of the shot better.

### Where upscaling goes in the process

- **Upscale only the shots you use.** Only shots picked in the edit get upscaled. Upscaling is mostly paid by length or GPU time, and seconds you cut are money wasted.
- **Upscale once, from the clean source.** Not twice, and not from a compressed export. Start from the file you downloaded from the generation.
- **One frame rate for the whole episode.** Interpolated shots mixed with plain ones stutter on playback. Interpolate everything or nothing. 60fps also looks more like live TV and less like film, so think twice for film-styled work.

## Checks before delivery

| Check | What to look at |
|---|---|
| Shape and size | Matches the platform, no black bars, nothing stretched |
| Frame rate | The same across the episode |
| Encoding | H.264 in MP4 is accepted almost everywhere. Give a generous bitrate: the platform compresses again, so hand it a clean source |
| Subtitle position | Inside the safe area, clear of the app's buttons (see [Sound after generation](post-sound-subtitles.md)) |
| Loudness | Every episode equally loud |
| Cover | Made separately at each platform's cover size; some vertical platforms also want a horizontal cover |
| AI label | In China, AI-generated content has had to be labelled since 1 September 2025; Douyin and Xiaohongshu have a declaration setting. On TikTok ads, turn on "This ad contains AI-generated content" |
| Spare versions | A clean cut without subtitles, and dialogue, effects and music as three separate tracks, for foreign versions and re-edits |

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) takes a frame shape (9:16 for phones) and a resolution when it makes video, and can do Draft mode and cheap low-resolution tries. Upscaling stays with your own outside tool.
