# 放大与交付：画幅、分辨率、平台规格和 AI 标识

成片发到哪里，决定了它的画幅、分辨率、要不要放大，以及上线前要办哪些手续、打哪些标识。画幅在生成时就定死了，所以这一章的内容要在开拍前读。

平台规格和规则来自各家的官方页面，表里写了出处，读取日期都是 2026-12-10。平台会改规则，上传前以当时的页面为准。没有官方出处的，标为「有报道」或「未核实」。

## 先定画幅

画幅要在生成前定，因为事后裁切代价很大。16:9 的横屏裁成 9:16，只剩原来宽度的三分之一左右：1080p 横屏裁出来是 608×1080，比直接生成的 720p 竖屏（720×1280）还小。反过来从竖屏裁横屏也一样。裁完人物常被切掉一半，构图全乱。

《万物生》画布（[ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench) 导出的 `sources/neowow-wanwusheng`）里 111 个生成视频的节点，105 个是 16:9，4 个 21:9，2 个 4:3，没有一个竖屏。提示词里大量写着「anamorphic widescreen 16:9」，构图、景深、人物站位全按横屏设计。这样的作品要出竖屏版，等于每个镜头重新构图。

两种画幅都要发时，我们的做法（推理）：选一个主画幅，大部分预算花在它上面；另一个画幅只做预告和切片要用的几个镜头，用同样的人设图按新画幅重新出首帧，再生成一次。

## 平台的官方规格

| 平台 | 画幅和分辨率 | 编码和帧率 | 时长和大小 | 出处 |
|---|---|---|---|---|
| YouTube Shorts | 竖屏或方形，最高 1080p | 推荐 MP4、H.264，按拍摄时的帧率上传；1080p 码率 8 Mbps（48 到 60 帧时 12 Mbps），720p 5 Mbps（7.5 Mbps）；音频 AAC-LC，48 kHz，立体声 384 kbps | 最长 3 分钟 | 官方：[Shorts 时长](https://support.google.com/youtube/answer/12779649)、[Shorts 分辨率](https://support.google.com/youtube/answer/10059070)、[推荐编码设置](https://support.google.com/youtube/answer/1722171) |
| TikTok（普通发布） | 每边 360 到 4096 像素 | 推荐 MP4、H.264，23 到 60 帧 | App 内上传最长 60 分钟；接口上传最大 4 GB | 官方：[TikTok 帮助](https://support.tiktok.com/en/using-tiktok/creating-videos/camera-tools)、[开放平台上传要求](https://developers.tiktok.com/doc/content-posting-api-media-transfer-guide)（后者是接口上传的要求） |
| TikTok 广告 | 9:16 至少 540×960 | 码率不低于 516 kbps | 最长 10 分钟，最大 500 MB | 官方：[TikTok 广告视频规格](https://ads.tiktok.com/help/article/video-ads-specifications) |
| Instagram Reels | 未找到普通发布的官方分辨率 | 未找到 | 最长 20 分钟，超过 3 分钟不会推荐给新观众 | 官方：[Instagram 帮助](https://help.instagram.com/2720958398006062) |
| Instagram Reels 广告 | 9:16，推荐 1440×2560 | H.264，固定帧率，逐行扫描；立体声 AAC 不低于 128 kbps | 最长 15 分钟，最大 4 GB | 官方：[Meta 广告指南](https://www.facebook.com/business/ads-guide/update/video/instagram-reels) |
| 抖音（开放平台接口上传） | 「720p（1280x720）及以上」 | 推荐 mp4、webm | 不超过 15 分钟；总大小 4 GB 以内，超过 300 MB 要分片 | 官方：[抖音开放平台](https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/video-management/douyin/create-video/upload-video)（接口上传的要求，创作者中心网页上传可能不同） |
| 快手、微信视频号、小红书 | 未找到 | 未找到 | 未找到 | 创作者中心的规格页要登录或者打不开 |
| 红果短剧、ReelShort、DramaBox 等短剧 App | 未找到 | 未找到 | 未找到 | 红果和 ReelShort 的合作方后台要登录；DramaBox 只公开了合作邮箱（[dramaboxapp.com/business](https://www.dramaboxapp.com/business)） |

国内微短剧常被引用的技术数字出自一份团体标准，不是平台规定，也不是国家标准：T/CEAP 1—2025《微短剧创作生产及内容审核技术规范》（中国民族影视艺术发展促进会，2025-10-20 实施）。它写的是竖屏画幅比 9:16，「分辩率宜为 1080×1920，且不应低于 1280×720，码率不应低于 5500 kbps，视频帧率应大于 25 帧/秒」（8.2.7.2），送审的成片为 MP4，音频 AAC，码率不低于 128 kbps（标准原文：[PDF](https://www.tvoao.com/userfiles/files/%E3%80%8A%E5%BE%AE%E7%9F%AD%E5%89%A7%E5%88%9B%E4%BD%9C%E7%94%9F%E4%BA%A7%E5%8F%8A%E5%86%85%E5%AE%B9%E5%AE%A1%E6%A0%B8%E6%8A%80%E6%9C%AF%E8%A7%84%E8%8C%83%E3%80%8B.pdf)）。团体标准自愿采用，不是平台的上传门槛。

从这些规格里能得出几条（推理）：

- 竖屏 1080×1920、H.264 编码的 MP4，上面每个平台都收。
- Shorts 最高只到 1080p，只发 Shorts 的片子放大到 4K 没有意义。
- 码率按 YouTube 的表给，或者再高一点。平台收到以后还会再压缩一遍，源文件越干净，压完越好看。

## 再定分辨率：试拍低，成片看用途

分辨率按用途选，不是越高越好。价格按秒数和分辨率算，见 README 的价格表。

- **试拍用 480p。** 构图、动作、节奏在 480p 都看得出来。Seedance 2.5 有草稿模式：先出 480p 草稿，选中的那条再直接转成 1080p 成片，保留原来的提示词和参考（见 [HaryAI 视频文档](https://haryai.com/docs/video.md)）。
- **竖屏短剧成片，720p 一般够用。** HaryAI 的[短剧制作页](https://haryai.com/zh/ai-short-drama)按 720p 出成片估算费用。手机上竖着看，平台还会再压一遍，这是我们的判断。
- **横屏、大屏、要放大到 4K 的，成片出 1080p。** 放大的效果取决于原片干不干净。

《万物生》画布 111 个生成节点里，56 个是 1080p，46 个 720p，9 个 480p。它是横屏电影，所以大部分镜头直接出 1080p。

## 放大

HaryAI 目前不卖放大，这一步用外部工具。

放大只把已有的画面描得更细。脸变了、手指多了、衣服换了，它修不了，原片里的错误会一起放大。它还会自己补细节，补上的不一定是原来的，所以人脸、皮肤、商品上的字放大后要再对一遍人设图。

《万物生》画布里有 31 个放大节点，28 个设成「视频高清 · 专业版 · 1080p · 60fps」。来源是 18 个 1080p 的生成、10 个 720p 的生成、6 个上传的视频。也就是说，720p 的镜头放大到 1080p，1080p 的镜头放大后补到 60 帧。画布里还有 10 处从放大后的视频上截一帧，再拿这一帧去生成下一张图或下一段视频：截帧当首帧，清楚的帧比模糊的好用。

放大放在哪一步（推理）：

- **只放大剪辑选中的镜头。** 剪掉的秒数放大了也是白花。
- **从生成下载的原文件放大一次。** 不要放大两次，也不要放大压缩过的导出文件。
- **全片一个帧率。** 补过帧和没补帧的镜头混在一起，播放时会一顿一顿的。YouTube 的推荐设置也是按拍摄时的帧率上传，不要在导出时临时改帧率。

## 国内上线微短剧：审核和片头

国家广电总局的《微短剧发展管理办法》（总局令第 16 号）2026 年 9 月 1 日起施行（官方：[国家广电总局](https://www.nrta.gov.cn/art/2026/7/31/art_1588_73827.html)）。和交付有关的几条：

- **什么算微短剧。** 「单集时长少于二十分钟」的剧集（第二条）。
- **分三类。** 一类、二类要向省级以上广电部门申请审核，拿许可证或批准文件；「三类微短剧由符合条件的播出单位履行内容管理职责，进行播前审核并标注节目编号」（第十七条）。没有这些的「不得播出」。按投资额划分的界线见 2025 年 2 月的通知：总投资不足 30 万元、又不是重点推荐的，由播出平台审核（官方：[国家广电总局](https://www.nrta.gov.cn/art/2025/2/5/art_113_70148.html)）。小团队做的 AI 短剧，多半走平台审核这一档。
- **片头要标编号。** 「片头应当在明显位置标注剧名、许可证号、批准文件编号、节目编号」（第二十七条）。片头要留出这个位置。
- **AI 剧每集加标识。** 「使用人工智能技术生成、制作的微短剧，制作机构和播出单位应当遵守国家有关规定，并依据有关规定在每集明显位置添加提示标识」（第三十四条）。是每一集，不是只有第一集。
- **个人上传走专门入口。** 2026 年 12 月 1 日的微短剧专项治理推进会提出「个人上传微短剧必须通过专门入口，并全量纳入审核管理」（官方：[国家广电总局](https://www.nrta.gov.cn/col/col112/art/2026/art_b3d6552e972a4bdaaf1143659e9e9fd7.html)）。

## AI 生成内容的标识

| 规则 | 要求 | 出处 |
|---|---|---|
| 《人工智能生成合成内容标识办法》，2025-09-01 施行 | 视频要「在视频起始画面和视频播放周边的适当位置添加显著的提示标识」（第四条）。用户发布生成内容，「应当主动声明并使用服务提供者提供的标识功能进行标识」，不得「恶意删除、篡改、伪造、隐匿」标识（第十条）。文件元数据里还要有隐式标识（第五条，这是生成服务的义务） | 官方：[国家网信办](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) |
| 强制性国家标准 GB 45438-2025《网络安全技术 人工智能生成合成内容标识方法》，2025-09-01 实施 | 标准存在、现行（官方：[国家标准全文公开系统](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=F32EA2A561F1886CD8D606513512D547)）。常被引用的视频条款：文字含「人工智能」或「AI」加「生成」或「合成」，位于起始画面的边或角，文字高度不低于画面最短边的 5%，持续不少于 2 秒 | 条款细节未核实：官方全文是图片版，我们没能读到原文，以上来自转录本 |
| 《微短剧发展管理办法》第三十四条 | AI 微短剧每集明显位置添加提示标识 | 官方：见上一节 |
| 抖音、快手、微信视频号、小红书 | 都有发布时的 AI 声明功能。抖音没声明的可能被平台标「疑似使用了AI生成技术」；视频号的入口在发表页的「添加标注」；小红书没声明的会被限制分发 | 有报道，平台原文未打开：[新浪财经](https://finance.sina.com.cn/roll/2025-09-01/doc-infnyyue1018761.shtml)、[新浪科技](https://finance.sina.com.cn/tech/2026-02-12/doc-inhmqffz9646093.shtml)、[腾讯新闻](https://news.qq.com/rain/a/20260428A05TXI00) |
| TikTok | 要求给「看起来真实」的 AI 内容打标签，没打的可能被删除、限制或由平台加标签。帮助页把动漫风格的生成内容也算作 AI 内容；打开 AI 生成内容开关「won't affect the distribution of your video」。带 C2PA 内容凭证的文件会被自动加标签，加上后去不掉 | 官方：[社区准则](https://www.tiktok.com/community-guidelines/en/integrity-authenticity)、[AI 内容帮助页](https://www.tiktok.com/support/faq_detail?id=7636670084747893268) |
| TikTok 广告 | AI 内容要用 AIGC 标签，或者清楚的说明、水印、贴纸标出来，没标的广告会被拒或受限 | 官方：[广告政策](https://ads.tiktok.com/help/article/tiktok-ads-policy-misleading-and-false-content)（经摘要工具读取） |
| YouTube | 看起来真实的 AI 内容要在 YouTube Studio 里声明（「AI use」选 Yes）；完全动画化的内容不用。声明「won't limit a video's audience or impact its eligibility to earn money」。另外，「generic or unoriginal templates giving the impression of mass production」做出的 AI 内容不能赚钱 | 官方：[AI 内容声明](https://support.google.com/youtube/answer/14328491)、[YouTube 合作伙伴计划政策](https://support.google.com/youtube/answer/1311392) |
| Instagram 和 Facebook（Meta） | 写实的视频或听起来真实的音频要加 AI 标签，发 Reels 时打开「Add AI label」；卡通、手绘、动画风格不用。2026-12-02 起，该标没标的内容不进推荐，账号也可能不进推荐 | 官方：[Instagram 帮助](https://help.instagram.com/761121959519495)、[Meta 新闻室](https://about.fb.com/news/2024/04/metas-approach-to-labeling-ai-generated-content-and-manipulated-media/) |

做 AI 短剧实际要做的事：

- **国内发布：** 每集片头放一行「AI 生成」之类的文字标识，发布时打开平台的 AI 声明。不要去掉生成工具加的水印和标识。字号和时长，GB 45438 的原文核对过以后再照做；上面那组数字可以先当参考。
- **海外发布，写实风格：** TikTok、YouTube、Instagram 三家都要声明。TikTok 和 YouTube 的官方说法都是声明本身不影响分发。
- **海外发布，动漫风格：** YouTube 和 Meta 不要求，TikTok 把它算作 AI 内容。开关打开不影响分发，我们的做法是打开。
- **不论哪种风格：** 不用没授权的真人脸和真人声音。总局 2026 年 11 月起的专项治理点名「盗脸」「偷声」（官方：[国家广电总局](https://www.nrta.gov.cn/art/2026/11/6/art_114_74410.html)），TikTok 也禁止未经许可使用普通人的形象。

## 交付前检查

| 检查项 | 看什么 |
|---|---|
| 画幅和尺寸 | 和平台规格一致，没有黑边，没有拉伸 |
| 帧率 | 全片一致，和生成时一样 |
| 编码 | MP4、H.264，码率不低于上面 YouTube 的推荐值 |
| 字幕和响度 | 见[后期声音](post-sound-subtitles.zh-CN.md) |
| 片头 | 国内上线留出剧名和节目编号的位置；AI 剧每集有标识 |
| 发布设置 | 打开平台的 AI 声明 |
| 备用版本 | 一版无字幕的干净成片，对白、音效、配乐三条分开的音轨 |

## 用 agent 来做

[HaryAI 插件](https://github.com/haryai-com/plugins)出视频时可以指定画幅（手机用 9:16）和分辨率，也能用草稿模式和低分辨率试拍。放大用你自己的外部工具。
