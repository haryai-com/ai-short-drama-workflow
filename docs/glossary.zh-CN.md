# 附录：术语中英对照

> 本附录是初稿，缺的词欢迎在 issue 里补充。

这份对照表收的是本仓库各章用到的词，按做一部剧的先后顺序排列。每个词给出英文说法和一句话解释，详细的用法看括号里的章节。

## 前期：剧本和设定

| 中文 | English | 意思 |
|---|---|---|
| 短剧 | short drama, micro-drama, vertical drama | 竖屏、每集一到两分钟、按集付费或看广告的连续剧 |
| 漫剧、动态漫 | anime drama, motion comic | 动画形式的短剧；动态漫指大部分镜头是静态画面加镜头运动（[漫剧](anime-drama.zh-CN.md)） |
| 钩子 | hook | 开头一两秒让人停下来、或结尾让人想看下一集的那个点 |
| 分集 | episode breakdown | 把整部故事拆成一集一集，每集一个钩子（[剧本拆集](script-to-episodes.zh-CN.md)） |
| 人设图、定妆图、三视图、四视图 | character sheet, turnaround sheet | 一个角色的标准参考图，每个镜头都拿它当参考（[人设图](character-sheets.zh-CN.md)） |
| 场景图 | set reference, location sheet | 一个场景的标准参考图，用大多数镜头会用的角度和光线 |
| 道具图 | prop sheet | 重要道具多个角度的参考图 |
| 色卡 | colour card, palette card | 一排色块加色号，锁住整部剧的配色 |
| 画风参考图 | style frame | 代表整部剧画风的一张图，漫剧尤其要用 |
| 音色参考、声音样本 | voice reference, voice sample | 一段角色的声音，作为音频参考交给模型，让音色保持一致（[声音设定](voices.zh-CN.md)） |

## 分镜和提示词

| 中文 | English | 意思 |
|---|---|---|
| 分镜 | storyboard | 把剧本拆成一个个镜头，每个镜头画一张图、写明景别和动作（[分镜](storyboard.zh-CN.md)） |
| 分镜表 | shot list | 文字版的分镜：镜号、景别、动作、台词、时长 |
| 分镜图 | storyboard frame | 分镜里每个镜头的那张图，常常直接当首帧 |
| 关键帧 | keyframe | 一个镜头里最重要的那一个画面，多用来做首帧 |
| 首帧 | first frame | 视频的第一个画面，模型从这张图开始往下生成 |
| 尾帧 | last frame | 视频的最后一个画面；可以指定，也可以从生成结果里取出来当下一段的首帧 |
| 参考图 | reference image | 交给模型的图，告诉它人物、场景、道具长什么样，但不规定画面从哪里开始 |
| 参考视频 | reference video | 交给模型的视频，用来参考动作、运镜或者接着拍（[参考视频](reference-video.zh-CN.md)） |
| 参考音频 | reference audio | 交给模型的声音，用来参考音色、节奏或者歌 |
| 视觉锚定 | visual anchor | 提示词里给每张参考图写的一行：它负责什么、哪些部件不能变 |
| 时间轴写法 | timeline prompt | 提示词按秒写：第 0 到 2 秒发生什么，第 2 到 4 秒发生什么 |
| 负面约束 | negative constraints | 提示词里写明不要什么，比如「不要慢动作」「无字幕」 |

## 镜头和运镜

| 中文 | English | 意思 |
|---|---|---|
| 景别 | shot size | 人物在画面里占多大：远景、全景、中景、近景、特写 |
| 特写 | close-up | 只拍脸，或者只拍一个物件 |
| 近景 | close shot, medium close-up | 胸口以上 |
| 中景 | medium shot | 腰部以上 |
| 全景 | wide shot, full shot | 人物全身加周围环境 |
| 空镜 | empty shot, cutaway of the place | 没有人物的环境镜头 |
| 插入镜头 | insert | 手、道具、屏幕之类的局部特写，插在两个镜头之间 |
| 反应镜头 | reaction shot | 拍听话的人、旁观的人的反应 |
| 正反打 | shot and reverse shot | 两人对话时，一个镜头拍一个人，来回切 |
| 轴线 | the 180-degree line | 两个人之间的连线；机位一直在同一侧，左右关系才不会乱 |
| 运镜 | camera movement | 推、拉、摇、移、跟、升降等摄影机的运动（[运镜](camera-moves.zh-CN.md)） |
| 手持 | handheld | 像人拿着摄影机，画面带一点自然的晃动 |
| 甩镜 | whip pan | 摄影机快速横甩，画面变成运动模糊，常用来转场 |
| 焦点转移 | rack focus, focus pull | 镜头里的焦点从一个物体移到另一个物体 |
| 一镜到底 | single continuous take, oner | 一整段不切镜头，靠人物和机位的运动撑起来 |
| 入画、出画 | enter frame, exit frame | 人物从画面边缘走进来或走出去 |

## 生成

| 中文 | English | 意思 |
|---|---|---|
| 文生视频 | text to video | 只用文字生成视频 |
| 图生视频 | image to video | 用首帧或参考图加文字生成视频 |
| 原生音频 | native audio, generated audio | 视频模型和画面一起生成的声音：对白、音效、环境音 |
| 对口型 | lip sync | 嘴型和台词对上；一起生成时自动对上，事后配音要用外部工具（[对白与口型](dialogue-lipsync.zh-CN.md)） |
| 试拍 | try, test take | 用低分辨率或便宜的模型先出一条，看构图和动作对不对 |
| 草稿 | draft (Draft mode) | Seedance 2.5 的草稿模式：先出 480p 草稿，选中的直接转成 1080p 成片 |
| 抽卡、重拍 | retake, regenerate | 同一个镜头再生成一次，从几条里挑一条 |
| 成片 | final | 定稿要用的那一条，或者剪好的整集 |
| 漂移、走样 | drift | 人物、衣服、画风在镜头之间或者一个镜头里慢慢变了（[连贯性](continuity.zh-CN.md)） |
| 视频编辑 | video edit | 在已有视频上改内容，比如 HappyWan 的 edit（[视频编辑](video-editing.zh-CN.md)） |
| 延长、续写 | extend | 接着已有视频往后生成，比如 HappyWan 的 extend |
| 内容审核 | moderation | 模型服务方拒绝某些内容的检查，被拒的任务会失败（[失败与审核](failures-moderation.zh-CN.md)） |
| Unlock 版本 | Unlock models | HaryAI 上内容限制更少、价格更高的 Seedance 版本 |

## 剪辑和后期

| 中文 | English | 意思 |
|---|---|---|
| 粗剪 | rough cut | 用分镜图或试拍先剪一遍，定节奏（[剪辑节奏](edit-rhythm.zh-CN.md)） |
| 硬切 | hard cut | 两个镜头直接接上，没有过渡 |
| 匹配剪辑 | match cut | 用相同的动作、形状或构图把两个镜头接起来 |
| 动作剪辑 | cut on action | 在动作进行到一半时切到下一个镜头，观众跟着动作走，看不出接缝 |
| J-cut、L-cut | J-cut, L-cut | 下一镜的声音先进来（J），或上一镜的声音拖到下一镜（L） |
| 节奏 | pacing, rhythm | 镜头长短和快慢的变化 |
| 音效 | sound effects | 动作发出的声音：脚步、开门、打击 |
| 环境音、底噪 | ambience, room tone | 一个地方本来就有的声音，铺在整场戏下面 |
| 配乐 | music, score | 后期加的音乐 |
| 混音 | mix | 把对白、音效、配乐的音量和关系调好（[后期声音](post-sound-subtitles.zh-CN.md)） |
| 分轨 | stems | 对白、音效、配乐分开导出的音轨，方便以后改配乐、做外语版 |
| 响度 | loudness | 整体听起来有多响，平台会按它统一音量 |
| 硬字幕、软字幕 | burned-in subtitles, subtitle file | 烧进画面的字幕；单独一份、可以换的字幕文件 |
| 安全区 | safe area | 画面里不会被平台按钮和文字挡住的区域 |
| 配音 | dubbing, voice-over | 后期给角色录上声音；也指外语版重新配的声音 |
| 本地化 | localisation | 把一部剧改成适合另一个市场：语言、字幕、画面里的字、文化细节（[海外短剧](overseas-drama.zh-CN.md)） |

## 交付

| 中文 | English | 意思 |
|---|---|---|
| 画幅 | aspect ratio | 画面宽高比，竖屏 9:16，横屏 16:9 |
| 竖屏、横屏 | vertical, horizontal (landscape) | 手机竖着看的画面；电脑电视横着看的画面 |
| 分辨率 | resolution | 480p、720p、1080p、4K，数字越大画面越清楚，价格也越高 |
| 放大、超分 | upscale, super-resolution | 用外部工具把视频放大到更高的分辨率（[放大与交付](upscale-delivery.zh-CN.md)） |
| 补帧 | frame interpolation | 在原有的帧之间补出新的帧，提高帧率 |
| 帧率 | frame rate, fps | 每秒多少帧 |
| 截帧 | frame grab | 从视频里取出一帧当图片用，比如当下一段的首帧 |
| 封面 | cover, thumbnail | 视频在列表里显示的那张图 |
| AI 标识 | AI label, AI disclosure | 平台要求的「本内容由 AI 生成」声明 |
| 口播、达人广告 | UGC ad, creator ad | 一个人对着镜头介绍商品的广告（[剧情带货广告](ugc-ads-drama.zh-CN.md)） |
