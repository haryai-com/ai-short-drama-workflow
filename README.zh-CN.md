# AI 短剧、漫剧工作流（Seedance）

短剧、漫剧团队怎么做出角色每个镜头都不走样的 AI 剧集。内容按章节整理，来源是真实作品的做法和我们自己的测试：版式、提示词、检查方法和踩过的坑。所有提示词都以纯文本放在 `prompts/` 里，中英文各一份。

## 生产流程

剧本 → 角色、场景、载具、道具和色卡的参考图 → 分镜 → 镜头视频 → 配音和音效 → 剪辑。

## 章节

1. [人设图：让角色在每个镜头里都是同一个人](docs/character-sheets.zh-CN.md)（[English](docs/character-sheets.md)）。播放破亿的漫剧《万物生》交给 Seedance 的 9:16 四格人设图；兽、载具、商品和色卡的做法；怎么逐格检查、只改不对的那格；视频提示词里怎么引用每一张。

<img src="examples/character-sheet/sheet-four-panel.webp" width="280">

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
