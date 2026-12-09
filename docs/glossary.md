# Appendix: glossary (Chinese and English)

> This appendix is a first draft; missing terms are welcome in the issues.

The terms used across this repo, in the order you meet them making a series. Each has its Chinese name and a one-line meaning; the chapter in brackets has the detail.

## Pre-production: script and design

| English | 中文 | Meaning |
|---|---|---|
| short drama, micro-drama, vertical drama | 短剧 | A vertical series with episodes of one to two minutes, paid per episode or ad-supported |
| anime drama, motion comic | 漫剧、动态漫 | A drawn short drama; a motion comic uses mostly still pictures with camera moves ([Anime dramas](anime-drama.md)) |
| hook | 钩子 | The moment in the first seconds that makes people stop, or at the end that makes them want the next episode |
| episode breakdown | 分集 | Splitting the whole story into episodes, each with a hook ([Script to episodes](script-to-episodes.md)) |
| character sheet, turnaround sheet | 人设图、定妆图、三视图、四视图 | The standard reference picture of a character, given to every shot ([Character sheets](character-sheets.md)) |
| set reference, location sheet | 场景图 | The standard reference of a place, at the angle and light most shots will use |
| prop sheet | 道具图 | Several angles of an important prop |
| colour card, palette card | 色卡 | A row of colour swatches with codes that fixes the palette of the series |
| style frame | 画风参考图 | One picture that stands for the look of the series; essential for anime |
| voice reference, voice sample | 音色参考、声音样本 | A clip of a character's voice given to the model as audio reference to keep the voice the same ([Voices](voices.md)) |

## Storyboard and prompts

| English | 中文 | Meaning |
|---|---|---|
| storyboard | 分镜 | The script broken into shots, each with a picture, shot size and action ([Storyboard](storyboard.md)) |
| shot list | 分镜表 | The storyboard in text: shot number, size, action, line, length |
| storyboard frame | 分镜图 | The picture for one shot in the storyboard, often used directly as the first frame |
| keyframe | 关键帧 | The most important picture in a shot, usually made into its first frame |
| first frame | 首帧 | The video's opening picture; the model generates onward from it |
| last frame | 尾帧 | The video's closing picture; it can be set, or taken from a result to start the next clip |
| reference image | 参考图 | An image showing the model what a person, place or prop looks like, without fixing where the picture starts |
| reference video | 参考视频 | A video given to the model for movement, camera work or continuing a shot ([Reference video](reference-video.md)) |
| reference audio | 参考音频 | Sound given to the model for a voice, a rhythm or a song |
| visual anchor | 视觉锚定 | The line in a prompt for each reference image: what it's for and which parts must not change |
| timeline prompt | 时间轴写法 | A prompt written by the second: what happens from 0 to 2 s, from 2 to 4 s |
| negative constraints | 负面约束 | What the prompt rules out, such as "no slow motion" or "no subtitles" |

## Shots and camera

| English | 中文 | Meaning |
|---|---|---|
| shot size | 景别 | How much of the frame a person fills: extreme wide, wide, medium, close, close-up |
| close-up | 特写 | Just the face, or just one object |
| close shot, medium close-up | 近景 | From the chest up |
| medium shot | 中景 | From the waist up |
| wide shot, full shot | 全景 | The whole body and the surroundings |
| empty shot | 空镜 | A shot of the place with nobody in it |
| insert | 插入镜头 | A close detail (hands, a prop, a screen) placed between two shots |
| reaction shot | 反应镜头 | The listener or onlooker reacting |
| shot and reverse shot | 正反打 | In a two-person exchange, one person per shot, cutting back and forth |
| the 180-degree line | 轴线 | The line between two people; the camera stays on one side so left and right stay put |
| camera movement | 运镜 | Push in, pull out, pan, track, follow, crane ([Camera moves](camera-moves.md)) |
| handheld | 手持 | As if a person holds the camera, with a little natural sway |
| whip pan | 甩镜 | A fast sideways swing that blurs the picture, often used as a transition |
| rack focus, focus pull | 焦点转移 | Focus moves from one thing to another within the shot |
| single continuous take, oner | 一镜到底 | A whole passage without a cut, carried by the people and the camera moving |
| enter frame, exit frame | 入画、出画 | A person walks in from, or out past, the edge of the frame |

## Generation

| English | 中文 | Meaning |
|---|---|---|
| text to video | 文生视频 | Video from text alone |
| image to video | 图生视频 | Video from a first frame or reference images plus text |
| native audio, generated audio | 原生音频 | Sound the video model makes with the picture: lines, effects, ambience |
| lip sync | 对口型 | Mouths matching the words; automatic when generated together, an outside tool for a later dub ([Dialogue and lip sync](dialogue-lipsync.md)) |
| try, test take | 试拍 | A first pass at low resolution or on a cheaper model to check framing and action |
| draft (Draft mode) | 草稿 | Seedance 2.5's Draft mode: a 480p draft first, and the one you pick turns into the 1080p final |
| retake, regenerate | 抽卡、重拍 | Generating the same shot again and picking the best of several |
| final | 成片 | The take that's used, or the finished cut episode |
| drift | 漂移、走样 | A person, costume or style slowly changing between shots or within one ([Continuity](continuity.md)) |
| video edit | 视频编辑 | Changing content in an existing video, such as HappyWan's edit ([Video editing](video-editing.md)) |
| extend | 延长、续写 | Generating onward from an existing video, such as HappyWan's extend |
| moderation | 内容审核 | The provider's check that refuses some content; refused tasks fail ([Failures and moderation](failures-moderation.md)) |
| Unlock models | Unlock 版本 | Seedance versions on HaryAI with fewer content limits, at a higher price |

## Editing and post

| English | 中文 | Meaning |
|---|---|---|
| rough cut | 粗剪 | A first edit from storyboard frames or tries, to set the rhythm ([Edit rhythm](edit-rhythm.md)) |
| hard cut | 硬切 | Two shots joined directly, with no transition |
| match cut | 匹配剪辑 | Two shots joined on the same action, shape or framing |
| cut on action | 动作剪辑 | Cutting mid-movement; the eye follows the movement and misses the seam |
| J-cut, L-cut | J-cut、L-cut | The next shot's sound arrives first (J), or the last shot's sound runs on (L) |
| pacing, rhythm | 节奏 | How shot lengths and speed change |
| sound effects | 音效 | Sounds of actions: footsteps, doors, hits |
| ambience, room tone | 环境音、底噪 | The sound a place has anyway, laid under a whole scene |
| music, score | 配乐 | Music added in post |
| mix | 混音 | Setting the levels and balance of dialogue, effects and music ([Sound after generation](post-sound-subtitles.md)) |
| stems | 分轨 | Dialogue, effects and music exported as separate tracks, for new music or foreign versions later |
| loudness | 响度 | How loud the whole thing sounds; platforms even out volume by it |
| burned-in subtitles, subtitle file | 硬字幕、软字幕 | Subtitles burned into the picture; a separate file that can be swapped |
| safe area | 安全区 | The part of the frame the app's buttons and text don't cover |
| dubbing, voice-over | 配音 | Voices recorded onto a character after the picture; also a foreign-language voice track |
| localisation | 本地化 | Adapting a series for another market: language, subtitles, text in the picture, cultural detail ([Overseas dramas](overseas-drama.md)) |

## Delivery

| English | 中文 | Meaning |
|---|---|---|
| aspect ratio | 画幅 | Width to height: 9:16 vertical, 16:9 horizontal |
| vertical, horizontal (landscape) | 竖屏、横屏 | A picture for a phone held upright; one for a computer or TV |
| resolution | 分辨率 | 480p, 720p, 1080p, 4K; higher is sharper and costs more |
| upscale, super-resolution | 放大、超分 | Raising a video to a higher resolution with an outside tool ([Upscaling and delivery](upscale-delivery.md)) |
| frame interpolation | 补帧 | Making new frames between existing ones to raise the frame rate |
| frame rate, fps | 帧率 | Frames per second |
| frame grab | 截帧 | Taking one frame from a video as a picture, for example the next clip's first frame |
| cover, thumbnail | 封面 | The picture shown for the video in a feed or list |
| AI label, AI disclosure | AI 标识 | The "made with AI" declaration platforms require |
| UGC ad, creator ad | 口播、达人广告 | An ad with one person introducing a product to camera ([Story-driven product ads](ugc-ads-drama.md)) |
