# AI 短剧、漫剧工作流（Seedance）

短剧、漫剧团队怎么做出角色每个镜头都不走样的 AI 剧集。内容按章节整理，来源是真实作品的做法和我们自己的测试：版式、提示词、检查方法和踩过的坑。所有提示词都以纯文本放在 `prompts/` 里，中英文各一份。

## 生产流程

剧本 → 角色、场景、载具、道具和色卡的参考图 → 分镜 → 镜头视频 → 配音和音效 → 剪辑。

## 章节

### 前期

1. [从故事到分集：短剧和漫剧的剧本怎么拆成能生成的单位](docs/script-to-episodes.zh-CN.md)
2. [人设图：让角色在每个镜头里都是同一个人](docs/character-sheets.zh-CN.md)
3. [场景、道具和色卡：让世界在每个镜头里也是同一个](docs/sets-props-palette.zh-CN.md)
4. [声音设定：每个角色一个固定的嗓音](docs/voices.zh-CN.md)
5. [分镜：从剧本到镜头表和分镜图](docs/storyboard.zh-CN.md)

### 拍摄

6. [镜头提示词：一条视频提示词写什么、按什么顺序写](docs/shot-prompts.zh-CN.md)
7. [多人同框：几个角色在一个镜头里怎么不串](docs/multi-character.zh-CN.md)
8. [运镜：每一种镜头运动是拿来做什么的](docs/camera-moves.zh-CN.md)
9. [动作戏：把一招拆成接触、力和结果](docs/action.zh-CN.md)
10. [对白和口型](docs/dialogue-lipsync.zh-CN.md)
11. [参考视频：照着一段片子拍](docs/reference-video.zh-CN.md)
12. [接镜：让下一个镜头接上上一个](docs/continuity.zh-CN.md)
13. [改片和续写：拍好的镜头改一处，或者接着往下拍](docs/video-editing.zh-CN.md)

### 后期

14. [后期声音：字幕、配乐、音效和混音](docs/post-sound-subtitles.zh-CN.md)（初稿）
15. [放大与交付：画幅、分辨率和平台规格](docs/upscale-delivery.zh-CN.md)（初稿）
16. [剪辑节奏：把生成的镜头剪成一集](docs/edit-rhythm.zh-CN.md)（初稿）

### 模型、成本和失败

17. [选模型：每个镜头交给哪个视频模型](docs/choosing-models.zh-CN.md)
18. [成本：一集短剧的钱花在哪里，能省在哪里](docs/cost.zh-CN.md)
19. [失败和审核：任务为什么失败，失败了怎么办](docs/failures-moderation.zh-CN.md)

### 类型打法

20. [漫剧：画风就是角色的一部分](docs/anime-drama.zh-CN.md)（初稿）
21. [真人短剧：观众拿真人的标准来看](docs/live-action-drama.zh-CN.md)（初稿）
22. [海外短剧：配音、字幕和本地化](docs/overseas-drama.zh-CN.md)（初稿）
23. [剧情带货广告：十几秒里的一个小故事](docs/ugc-ads-drama.zh-CN.md)（初稿）

### 附录

24. [附录：《万物生》画布](docs/wanwusheng-canvas.zh-CN.md)
25. [附录：术语中英对照](docs/glossary.zh-CN.md)（初稿）

每一章都有英文版，见 [README.md](README.md)。

<img src="examples/character-sheet/sheet-four-panel.webp" width="280">

## 实测例子

下面每一条都是在 HaryAI 上用能说明问题的低配置拍的（多数 480p，5 秒），都用 Lin 的人设图：

| 片子 | 说明了什么 | 章节 |
|---|---|---|
| [Lin 说一句台词](examples/clips/lin-speaks-reference-audio.mp4) | 先用配音工具配好音，作为参考音频交进去，台词一字不差 | [对白和口型](docs/dialogue-lipsync.zh-CN.md) |
| [Lin 奔跑（草稿）](examples/clips/lin-runs-draft-480p.mp4) | Seedance 2.5 草稿，同时拿到尾帧 | [成本](docs/cost.zh-CN.md) |
| [Lin 在站台上跑](examples/clips/lin-platform-reference-video.mp4) | 照搬我们自己片子的运镜，别的都不带 | [参考视频](docs/reference-video.zh-CN.md) |
| [Lin 停下回头](examples/clips/lin-continues-from-last-frame.mp4) | 尾帧接镜：画面无缝，但没有人设图，脸会走样 | [接镜](docs/continuity.zh-CN.md) |

## 花多少钱

[HaryAI](https://haryai.com/zh?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow) 上的价格和官方价对比：

| | HaryAI | 官方价 |
|---|---|---|
| 一张人设图（Seedream 5.5，2K，用一张照片） | $0.034 | $0.043 |
| Seedance 2.5，720p，每秒 | $0.203 | $0.231 |
| Seedance 2.5 Flash，720p，每秒 | $0.133 | $0.151 |

## 交给 agent 来做

[HaryAI 插件](https://github.com/haryai-com/plugins)可以装在 Claude Code、Codex 和其他 agent 里，按这些章节的做法出人设图、逐格检查、写好每个镜头的提示词。在 Claude Code 里：

```
claude plugin marketplace add haryai-com/plugins
claude plugin install haryai@haryai
```

然后对它说：「用这张照片给女主做人设图，后面要用 Seedance 拍。」更多见[人设图说明页](https://haryai.com/zh/ai-character-sheet?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow)。

## 许可

MIT。示例图片是为本仓库制作的。
