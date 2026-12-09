# 海外短剧：语言、配音和平台规矩

做给海外观众的 AI 短剧，流程和国内一样，难点在语言和平台。这一章依据的是海外 AI 短剧的公开报道和平台的公开规则。具体某部海外爆款用什么配音、怎么对口型，我们没找到当事人的公开说法，这部分只写推理，并标出来。

## 海外 AI 短剧现在的样子

| 事实 | 来源 |
|---|---|
| 中国以外的头部短剧 App 上，新上线作品里 AI 作品的占比：2026 年一季度 3%，二季度 28%，三季度约三分之二（Owl & Co 统计 20 个平台） | 有报道：[The Hollywood Reporter（Yahoo 转载）](https://www.yahoo.com/entertainment/tv/articles/two-thirds-microdramas-released-latest-140000917.html) 2026-10-20 |
| 三季度表现最好的 AI 作品是 ReelShort 的 *The Great and Powerful Genie*；但在 ReelShort 上，真人作品上线 30 天后仍留在播放量前 10% 的概率比 AI 作品高 | 有报道：同上 |
| *Genie* 是 ReelShort 自家真人剧 *Djinn Under Contract* 的 AI 动画重制版，剧本大部分沿用，54 天后上线。真人版上线 30 天播放 6870 万，AI 版 1.339 亿；三季度 ReelShort 和 DramaBox 上有 87 部这样的重制 | 网传：[Lab Thoughts（Substack，引 Owl & Co）](https://labthoughts.substack.com/p/when-a-microdrama-gets-a-second-version) 2026-10-22 |
| 美国真人微短剧拍 10 天要 10 万到 25 万美元，AI 版 6 万到 10 万；ReelShort、DramaBox、DramaWave 的真人新剧 7 月到 11 月减少近 70% | 有报道：[TheWrap（Yahoo 转载）](https://www.yahoo.com/entertainment/tv/articles/microdrama-gold-rush-already-over-140000979.html) 2026-12-09 |
| *Fruit Love Island*：一个匿名账号用英语做的竖屏 AI 剧，画面、配音、剧本都用了生成式 AI，戏仿真人恋爱综艺 *Love Island*。2026 年 3 月 13 日起在 TikTok 和 YouTube 上发，28 集，每集 2 到 4 分钟，九天涨了 300 多万粉丝 | 有报道：[Wikipedia（引 CNN、WSJ、BBC 等）](https://en.wikipedia.org/wiki/Fruit_Love_Island) |
| 长沙一家公司把国内一部热门短剧改成 AI 短剧投海外，英语、西班牙语、葡萄牙语三个版本一起上线，最高冲到海外 AI 短剧日榜第五，两个月进账近百万元 | 有报道：[新华社（21 财经转载）](https://m.21jingji.com/article/20261110/herald/142848f44e2e98ffad9758c29776369e.html) 2026-11-10 |
| 同一篇报道：马栏山的 AI 配音字幕平台支持 40 多种语言，120 分钟的字幕翻译从至少 3 天缩到 4 到 5 小时，到 10 月已为 1.6 万部次短剧做过翻译和配音 | 有报道：同上 |

这些放在一起，能看出两种做法：

- **用目标语言直接做。** *Fruit Love Island* 从一开始就是英语的，台词、配音、画面一起生成。ReelShort 的 *Genie* 是拿已经验证过的英语剧本重做成 AI 版。
- **国内剧改编后多语言铺开。** 长沙那家公司是先改成 AI 版，再一次出三种语言，翻译和配音交给 AI 平台。

还有一条值得记住：AI 剧在新作品里已经占多数，但在 ReelShort 上，真人剧更容易长期留在前排。AI 能降低做一部剧的成本，观众能看多久，还是看剧本身。

## 两条路怎么选（推理）

下面这张表是按制作原理推出来的，没有哪个团队公开过对比数据：

| | 用目标语言直接生成 | 先做一个版本，再配音加字幕 |
|---|---|---|
| 口型 | 声音和画面一起出，口型对得上 | 换语言后口型对不上，要用外部对口型工具，或者接受 |
| 一部剧铺几种语言 | 每种语言重新生成说话的镜头 | 画面只做一次，每种语言多一次配音和字幕 |
| 更适合 | 主攻一个市场；近景对白多的写实剧 | 同时铺很多市场；动画风格；对白少的戏 |

两条路可以混用：主市场直接生成，其他市场配音加字幕。对口型和配音工具 HaryAI 不卖，用外部工具。

## 直接生成：语言写进提示词

视频模型说什么语言、什么口音，写在提示词里。《万物生》画布（[ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench) 导出的 `sources/neowow-wanwusheng`）指定方言的写法可以照搬：6 条写了天津话（「所有对白天津话发音」），7 条提到粤语，还有的写「所有对白Mandarin Chinese普通话邵氏配音腔」。外语也一样：台词用目标语言写在引号里，再写一句全部对白用哪国口音。台词本身要由母语者写或者改过，念得再自然，直译的台词也是翻译腔。正式生成前，先用 480p 试一个说话的镜头，听语言、口音和语速。

提示词例子：[`prompts/overseas-dialogue.zh.txt`](../prompts/overseas-dialogue.zh.txt)（英文版 [`.en.txt`](../prompts/overseas-dialogue.en.txt)）。

## 事后本地化：从干净的版本开始

走配音加字幕这条路，成片时就要留好：一版没有烧字幕的干净成片，对白、音效、配乐分开的音轨，一份对好时间的字幕文件。换语言只换对白那一轨（见[后期声音与字幕](post-sound-subtitles.zh-CN.md)）。画面里的招牌、屏幕、包装上的字，模型常画成中文或乱码，必须看清的字后期做。

## 平台规矩

- **YouTube**：看起来真实的 AI 生成或修改过的内容要声明；明显不真实的、动画的、只用 AI 写剧本或字幕的不用。动画类 AI 内容的标签显示在展开的简介里（官方：[YouTube 帮助](https://support.google.com/youtube/answer/14328491?hl=en)）。
- **TikTok**：社区准则要求给「看起来真实的场景或人物」的 AI 内容打标签，没打的可能被删、限流或由平台加标签（官方：[TikTok 社区准则](https://www.tiktok.com/community-guidelines/en/integrity-authenticity)，2026-09-24 起生效的版本）。
- **原创性**：*Fruit Love Island* 爆了之后，一位创作者公开说它抄了她的系列 *How Different Fruits Act*（有报道：[TODAY（Yahoo 转载）](https://www.yahoo.com/entertainment/articles/black-creator-says-ai-fruit-164743401.html) 2026-04-06）。拿别人的创意做 AI 版，海外一样会被指出来。

ReelShort、DramaBox 这类 App 对 AI 内容有什么标注要求，我们没找到公开的规则。
