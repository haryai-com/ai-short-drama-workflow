# Upscaling and delivery: frame shape, resolution, platform specs and AI labels

Where the episode will play decides its frame shape, its resolution, whether it needs upscaling, and which approvals and labels it needs before it goes live. The shape is fixed at generation, so read this chapter before you shoot.

Platform specs and rules come from each platform's official pages, linked in the tables. All were read on 2026-12-10. Platforms change their rules, so check the page again before you upload. Anything without an official source is marked "reported" or "unverified".

## The shape first

Decide the shape before generating, because cropping later costs a lot. Cropping a 16:9 frame to 9:16 keeps about a third of the width. A 1080p horizontal frame gives you 608×1080, smaller than a 720p clip generated as vertical (720×1280). Cropping vertical to horizontal is the same. People get cut in half and the composition falls apart.

In the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`), 105 of the 111 generation nodes are 16:9, 4 are 21:9 and 2 are 4:3. None is vertical. Many prompts say "anamorphic widescreen 16:9", and the framing, depth and blocking are all designed for a wide frame. A vertical version of work like that means reframing every shot.

If you need both shapes, here is what we do (reasoning): pick a main shape and spend most of the budget on it. In the other shape, make only the few shots the trailers and clips need, with new first frames made from the same character sheets, and generate them again.

## Official platform specs

| Platform | Shape and resolution | Encoding and frame rate | Length and size | Source |
|---|---|---|---|---|
| YouTube Shorts | Vertical or square, up to 1080p | MP4 and H.264 recommended, uploaded at the frame rate it was recorded; 1080p at 8 Mbps (12 Mbps at 48 to 60 fps), 720p at 5 Mbps (7.5 Mbps); audio AAC-LC, 48 kHz, stereo 384 kbps | Up to 3 minutes | Official: [Shorts length](https://support.google.com/youtube/answer/12779649), [Shorts resolution](https://support.google.com/youtube/answer/10059070), [recommended upload encoding](https://support.google.com/youtube/answer/1722171) |
| TikTok (regular posts) | 360 to 4096 px per side | MP4 and H.264 recommended, 23 to 60 fps | Up to 60 minutes uploaded in the app; up to 4 GB through the API | Official: [TikTok help](https://support.tiktok.com/en/using-tiktok/creating-videos/camera-tools), [Content Posting API](https://developers.tiktok.com/doc/content-posting-api-media-transfer-guide) (the API's requirements) |
| TikTok ads | 9:16 at 540×960 or more | Bitrate at least 516 kbps | Up to 10 minutes, 500 MB | Official: [TikTok video ad specs](https://ads.tiktok.com/help/article/video-ads-specifications) |
| Instagram Reels | No official resolution found for regular posts | Not found | Up to 20 minutes; reels over 3 minutes aren't recommended to new audiences | Official: [Instagram help](https://help.instagram.com/2720958398006062) |
| Instagram Reels ads | 9:16, 1440×2560 recommended | H.264, constant frame rate, progressive; stereo AAC at 128 kbps or more | Up to 15 minutes, 4 GB | Official: [Meta ads guide](https://www.facebook.com/business/ads-guide/update/video/instagram-reels) |
| Douyin (open-platform API upload) | "720p (1280x720) 及以上" (720p or above) | mp4 or webm recommended | Up to 15 minutes; up to 4 GB, chunked over 300 MB | Official: [Douyin open platform](https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/video-management/douyin/create-video/upload-video) (API uploads; the creator-centre uploader may differ) |
| Kuaishou, WeChat Channels, Xiaohongshu | Not found | Not found | Not found | Their creator-centre spec pages need a login or wouldn't open |
| Short-drama apps (Hongguo, ReelShort, DramaBox and others) | Not found | Not found | Not found | Hongguo's and ReelShort's partner back ends need a login; DramaBox only lists partnership emails ([dramaboxapp.com/business](https://www.dramaboxapp.com/business)) |

The technical numbers often quoted for Chinese micro-dramas come from a group standard. It is not a platform rule and not a national standard: T/CEAP 1—2025 《微短剧创作生产及内容审核技术规范》 (China Ethnic Film and Television Art Development Promotion Association, in force 2025-10-20). It sets a 9:16 vertical frame, resolution "宜为 1080×1920，且不应低于 1280×720" (1080×1920 preferred, not below 1280×720), bitrate not below 5500 kbps and frame rate above 25 fps (8.2.7.2), and a review copy in MP4 with AAC audio at 128 kbps or more (the standard: [PDF](https://www.tvoao.com/userfiles/files/%E3%80%8A%E5%BE%AE%E7%9F%AD%E5%89%A7%E5%88%9B%E4%BD%9C%E7%94%9F%E4%BA%A7%E5%8F%8A%E5%86%85%E5%AE%B9%E5%AE%A1%E6%A0%B8%E6%8A%80%E6%9C%AF%E8%A7%84%E8%8C%83%E3%80%8B.pdf)). A group standard is voluntary and isn't an upload limit.

What follows from these (reasoning):

- A 1080×1920 H.264 MP4 is accepted by every platform above.
- Shorts tops out at 1080p, so upscaling to 4K is wasted on anything going only to Shorts.
- Give at least YouTube's bitrates. The platform compresses again, and a cleaner source survives that better.

## Then the resolution: low for tries, the use decides the final

Pick resolution by use, not as high as possible. Price goes by seconds and resolution; see the price table in the README.

- **Tries at 480p.** Framing, action and timing all show at 480p. Seedance 2.5 has Draft mode: a 480p draft first, then the one you pick turns straight into the 1080p final with the same prompt and references (see [HaryAI's video docs](https://haryai.com/docs/video.md)).
- **720p is usually enough for a vertical short drama.** HaryAI's [short drama page](https://haryai.com/en/ai-short-drama) budgets the final at 720p. It's watched upright on a phone and compressed again by the app; that part is our judgment.
- **1080p for horizontal, big screens, or anything going to 4K.** An upscale is only as good as its source.

Of the canvas's 111 generation nodes, 56 are 1080p, 46 are 720p and 9 are 480p. It's a widescreen film, so most shots went straight to 1080p.

## Upscaling

HaryAI doesn't sell upscaling today, so this step uses an outside tool.

Upscaling draws the existing picture in more detail. It can't fix a face that changed, an extra finger or a different jacket, and mistakes get enlarged too. It also invents detail, and the invented detail isn't always what was there. Check faces, skin and product text against the character sheet again after upscaling.

The 万物生 canvas has 31 upscale nodes; 28 are set to "视频高清 · 专业版 · 1080p · 60fps" (HD, pro, 1080p, 60fps). Their sources: 18 from 1080p generations, 10 from 720p generations and 6 from uploaded videos. So 720p shots were raised to 1080p, and 1080p shots were upscaled and interpolated to 60fps. In 10 places the canvas also grabs a frame from an upscaled clip and feeds it to the next image or video. As a first frame, a sharp frame works better than a soft one.

Where upscaling goes (reasoning):

- **Upscale only the shots picked in the edit.** Seconds you cut are money wasted.
- **Upscale once, from the file you downloaded from the generation.** Not twice, and not from a compressed export.
- **One frame rate for the whole episode.** Interpolated shots mixed with plain ones stutter on playback. YouTube's recommended settings also say to upload at the recorded frame rate, so don't change it on export.

## Releasing a micro-drama in China: review and opening titles

The National Radio and Television Administration's 《微短剧发展管理办法》 (NRTA Order No. 16) has applied since 1 September 2026 (official: [NRTA](https://www.nrta.gov.cn/art/2026/7/31/art_1588_73827.html)). The parts that touch delivery:

- **What counts as a micro-drama.** A series with episodes "少于二十分钟" (under twenty minutes) (Article 2).
- **Three classes.** Classes 1 and 2 need review by a provincial or higher authority and a licence or approval. Class 3 is reviewed by the platform that airs it, which assigns a programme number (Article 17). Without these it may not air. The investment thresholds are in a February 2025 notice: under 300,000 yuan in total and not featured, the platform reviews it (official: [NRTA](https://www.nrta.gov.cn/art/2025/2/5/art_113_70148.html)). A small team's AI drama will usually fall in that tier.
- **Numbers in the opening titles.** The opening titles must show the title, licence number, approval number and programme number in a visible place (Article 27). Leave room for them.
- **A label on every episode of an AI drama.** "使用人工智能技术生成、制作的微短剧……在每集明显位置添加提示标识" (micro-dramas generated or made with AI add a notice in a visible place in every episode) (Article 34). Every episode, not only the first.
- **Individual uploads go through a dedicated entrance.** The NRTA meeting on 1 December 2026 said "个人上传微短剧必须通过专门入口，并全量纳入审核管理" (micro-dramas uploaded by individuals must go through a dedicated entrance and all be reviewed) (official: [NRTA](https://www.nrta.gov.cn/col/col112/art/2026/art_b3d6552e972a4bdaaf1143659e9e9fd7.html)).

## Labelling AI-generated content

| Rule | What it requires | Source |
|---|---|---|
| China's 《人工智能生成合成内容标识办法》 (Measures for Labelling AI-Generated Synthetic Content), in force 2025-09-01 | Video gets a prominent notice "在视频起始画面和视频播放周边的适当位置" (on the opening frame and in a suitable place around the playing video) (Article 4). A user who publishes generated content "应当主动声明并使用服务提供者提供的标识功能进行标识" (must declare it and use the platform's labelling function), and no one may maliciously remove, alter, forge or hide labels (Article 10). The file's metadata also carries an implicit label (Article 5; that is the generation service's duty) | Official: [CAC](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) |
| Mandatory national standard GB 45438-2025 (labelling methods for AI-generated content), in force 2025-09-01 | The standard exists and is current (official: [national standards portal](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=F32EA2A561F1886CD8D606513512D547)). The video clause as usually quoted: text containing "人工智能" or "AI" with "生成" or "合成", at an edge or corner of the opening frame, text height at least 5% of the frame's shorter side, on screen for at least 2 seconds | Clause details unverified: the official full text is image-only and we couldn't read the original; these come from a transcription |
| 《微短剧发展管理办法》 Article 34 | AI micro-dramas carry a notice in every episode | Official: see the section above |
| Douyin, Kuaishou, WeChat Channels, Xiaohongshu | All have an AI declaration when you post. Douyin may tag undeclared content as suspected AI; Channels has it under 「添加标注」 on the posting page; Xiaohongshu limits the reach of undeclared content | Reported, platform originals not opened: [Sina Finance](https://finance.sina.com.cn/roll/2025-09-01/doc-infnyyue1018761.shtml), [Sina Tech](https://finance.sina.com.cn/tech/2026-02-12/doc-inhmqffz9646093.shtml), [Tencent News](https://news.qq.com/rain/a/20260428A05TXI00) |
| TikTok | Requires a label on AI content showing realistic-looking scenes or people; unlabelled content may be removed, restricted or labelled by TikTok. The help page counts anime-style generated content as AI content, and turning on the AI-generated content setting "won't affect the distribution of your video". Files carrying C2PA Content Credentials are labelled automatically, and that label can't be removed | Official: [Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity), [AI content help page](https://www.tiktok.com/support/faq_detail?id=7636670084747893268) |
| TikTok ads | Disclose AI content with the AIGC label, or a clear disclaimer, caption, watermark or sticker; undisclosed ads are rejected or restricted | Official: [ads policy](https://ads.tiktok.com/help/article/tiktok-ads-policy-misleading-and-false-content) (read through a summarising fetch) |
| YouTube | Realistic AI content must be disclosed in YouTube Studio ("AI use": Yes); fully animated content needn't be. Disclosing "won't limit a video's audience or impact its eligibility to earn money". Separately, AI content "made with generic or unoriginal templates giving the impression of mass production" can't earn money | Official: [AI disclosure](https://support.google.com/youtube/answer/14328491), [YouTube Partner Program policies](https://support.google.com/youtube/answer/1311392) |
| Instagram and Facebook (Meta) | Photorealistic video or realistic-sounding audio needs an AI label: turn on "Add AI label" when posting a reel. Cartoon, hand-drawn and animated styles don't. Since 2026-12-02, content that should have been labelled and wasn't is left out of recommendations, and the profile may be too | Official: [Instagram help](https://help.instagram.com/761121959519495), [Meta newsroom](https://about.fb.com/news/2024/04/metas-approach-to-labeling-ai-generated-content-and-manipulated-media/) |

What an AI short-drama maker actually has to do:

- **Releasing in China:** put a line of text such as "AI 生成" on the opening of every episode, and turn on the platform's AI declaration when you post. Don't remove watermarks or labels the generation tool added. For the text size and duration, follow GB 45438 once you've checked the original; the numbers above are a starting point.
- **Overseas, realistic style:** declare on TikTok, YouTube and Instagram. TikTok and YouTube both say the declaration itself doesn't affect distribution.
- **Overseas, anime style:** YouTube and Meta don't require it; TikTok counts it as AI content. The setting doesn't affect distribution, so we turn it on.
- **Any style:** don't use a real person's face or voice without permission. The NRTA campaign running from November 2026 names "盗脸" and "偷声" (stolen faces and stolen voices) (official: [NRTA](https://www.nrta.gov.cn/art/2026/11/6/art_114_74410.html)), and TikTok bans using a private adult's likeness without permission.

## Checks before delivery

| Check | What to look at |
|---|---|
| Shape and size | Matches the platform spec, no black bars, nothing stretched |
| Frame rate | The same across the episode, as generated |
| Encoding | H.264 in MP4, bitrate at least YouTube's recommendation above |
| Subtitles and loudness | See [Sound after generation](post-sound-subtitles.md) |
| Opening titles | For release in China, room for the title and programme number; an AI notice on every episode of an AI drama |
| Posting settings | The platform's AI declaration turned on |
| Spare versions | A clean cut without subtitles; dialogue, effects and music as three separate tracks |

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) takes a frame shape (9:16 for phones) and a resolution when it makes video, and can do Draft mode and cheap low-resolution tries. Upscaling stays with your own outside tool.
