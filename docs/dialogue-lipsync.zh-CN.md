# 对白和口型

短剧靠台词推进。这一章讲怎么让角色在镜头里把台词说对、口型对上，以及什么时候让模型自己出声、什么时候先配好音再交进去。嗓音怎么定，见[声音设定](voices.zh-CN.md)。

## 两条路

**一、模型原生出声。** 打开声音，台词写在引号里，模型生成画面的同时生成这句台词和口型。省事，适合路人台词、试片。代价是嗓音每个镜头不一样，偶尔改字。

**二、先配音，再交给模型。** 先用配音工具把台词念好，作为参考音频交进去，提示词里写「音频1 是她的台词和她的嗓音」，模型按这段音频出画面和口型。嗓音和台词都由你定。

主角、反复出场的角色、要求一字不差的台词，走第二条。

## 实测：Lin 说一句英文台词

我们先用配音工具念了一句台词（[`lin-line.wav`](../examples/clips/lin-line.wav)，3.9 秒）：

> You told me this city never sleeps. Tonight, neither do I.

然后把 Lin 的人设图和这段音频一起交给 Seedance 2.0 mini（480p，5 秒，9:16，打开声音）。提示词：

```
Image 1 is the character sheet for Lin: keep her face, slick black low ponytail, black hooded zip jacket, black T-shirt, dark trousers and white sneakers exactly as in image 1. Audio 1 is her line and her voice. Night, a rainy neon-lit city street, wet pavement reflecting pink and blue signs. Lin walks into frame, stops, turns to the camera and says the line in audio 1 in that voice, with lip sync. Medium close-up, slow push-in, soft rain, cinematic.
```

结果（[视频](../examples/clips/lin-speaks-reference-audio.mp4)）：

<img src="../examples/clips/lin-speaks-reference-audio-frames.webp" width="600">

把成片的声音转回文字，是「You told me this city never sleeps. Tonight neither do I.」，和配音一字不差。人物和人设图一致：她走进画面、停下、对着镜头说完这句。

这一条用的是 Seedance 里最便宜的 2.0 mini 和最低的 480p。至少在台词短、人正对镜头的时候，这样的设置也能对上口型。

## 写台词镜头的几个判断

- **一个镜头里说多少字。** 镜头时长要装得下台词，还要留出停顿和反应。台词念完的时间先量出来（配音的时长就是），再决定镜头几秒。《万物生》第 093 条写的是「副手台词的尾音"邀请函"在末帧前完成」，就是不让台词被镜头切断。
- **谁在说话要写清楚。** 多人同框时，每人一行，名字后面接嗓音和语气，再接台词。不写清楚，模型可能让错的人张嘴。见[多角色同框](multi-character.zh-CN.md)。
- **画外音单独说明。** 说话的人不在画面里，写「画外音，从画面后方传来」。否则模型会让画面里的人对口型。
- **语速写成数字更稳。** 「语速快」因人而异，《万物生》写「语速约每秒 7 字以上」。英文可以写每秒几个词。
- **情绪写成可见的动作。** 「生气」不如「咬着牙说，说完别过脸」。按我们的经验，模型照着动作演，比照着形容词演稳。
- **不要字幕。** 模型会把台词烧进画面，字还常常是错的。《万物生》111 条视频提示词里有 36 条写了「无字幕」。字幕在后期加。

## 什么时候口型会出问题

- 台词很长，或者几个人抢着说。拆成几个镜头，一个镜头一个人说一段。
- 脸太小或侧着。口型在远景和侧脸上看不清，模型也对不准。要特写台词，就给特写。
- 中英文混说、数字、专有名词。先在配音里念对，再交进去。
- 嗓音描述和参考音频矛盾。见[声音设定](voices.zh-CN.md)。

## 给已有视频重新对口型

模型原生出声只能在生成时对口型。片子已经拍好、要换一句台词或换一种语言（比如出海配英文），要用专门的对口型工具重新处理画面，HaryAI 目前不卖这类模型，这一步用外部工具。另一个办法是用新台词的配音作为参考音频，重拍这个镜头。

## 用 agent 来做

[HaryAI 插件](https://github.com/haryai-com/plugins)出视频时用 `--ref-audio` 带上配音，用 `--audio` 打开声音，并在提示词里写明哪段音频是谁的台词。上面的例子就是一个全新的 agent 照插件的步骤写出的命令。
