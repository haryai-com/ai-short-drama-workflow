# Live-action dramas: viewers judge them as real people

The biggest difference between a photoreal AI short drama and an anime drama is that viewers compare it with real actors and real rooms. This chapter covers two things: how to make it look real, and where the faces come from and how platforms police them. It rests on works whose making was reported in public, and on what platforms and regulators have said.

## How some works were made

| Work | What was reported | Source |
|---|---|---|
| 《纸手机》 (*Paper Phone*, about 5 minutes, no live actors) | Two people, 3 days, tens of millions of plays. The only real prop is the hand-drawn paper phone, because AI-generated drawing movements came out "too smooth" | Reported: [Nandu via Sichuan Online](https://cbgc.scol.com.cn/news/7460798) 2026-04-06, [Beijing Daily](https://news.bjd.com.cn/2026/04/02/11667242.shtml) 2026-04-02 |
| 《斩仙台AI真人版》 (81 episodes) | 12 people. Storyboards took over 20 days, the whole thing about 30. About 40 shots per episode. Over 100 million plays in 6 days. AI struggles with complex emotions such as "suppressed anger" and "restrained joy", so the team made up for it with slow motion, close-ups and sound | Reported: [Red Star News on Tencent News](https://news.qq.com/rain/a/20260325A04TMO00) 2026-03-25 |
| 《丧尸清道夫》 (*Zombie Cleaner*) | One person, 10 days, Seedance 2.0, over 46 million Douyin views. The lead is a robot with a pixel-screen face, because "a real face can deform after a few shots" | Reported: [Tencent News](https://news.qq.com/rain/a/20260515A09X1300) 2026-05-15 |
| 《霍去病》 (*Huo Qubing*) | The viral story was "3 people, 48 hours, 3,000 yuan, 80 episodes". The director says the team was close to 20 people, the 3,000 yuan was compute only, 48 hours was working time, and there are just two clips of 4 and 6 minutes | Reported: [Newrank on Tencent News](https://news.qq.com/rain/a/20260309A07RZF00) 2026-03-10 |

《霍去病》 is here as a warning. Many "a few people, a few days, a few hundred yuan" stories about AI dramas are hearsay. Go back to what the makers themselves said.

## Looking real: three lessons from the reports

**Write the body, not the emotion word.** The 《斩仙台》 team found complex emotion the hardest part and covered it with camera language. The photoreal passages of the 万物生 canvas (the `sources/neowow-wanwusheng` export in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)) show another way: instead of "surprised", say what the body does.

> 瞬间表情变化——眉头皱起，嘴巴微张，肩膀和胸口微微抽紧，是真实人吃了一惊的反应（不是影视剧那种夸张表演，是日常生活里真实的"卧槽"反应）。
>
> (A sudden change: brows knit, mouth slightly open, shoulders and chest tighten a little. A real person's start of surprise, not screen acting, the everyday "oh shit" reaction.)

Of the canvas's 98 distinct video prompts, 12 say "not exaggerated" (in Chinese or English) and 11 say "restrained". The character sheets chapter hit the same problem: ask for a smile, get a toothy grin, and the face looks fake at once (see [character sheets](character-sheets.md)).

**When AI can't make something look right, replace it.** In 《纸手机》 the drawing motion was too smooth, so a real prop went in. In 《丧尸清道夫》 a human face wouldn't hold, so the lead has none. Test first, find what gives it away, then decide: rewrite the prompt, shoot it for real, or write around it.

**Every shot needs a camera you can name.** The canvas's photoreal passages ask for handheld in 34 prompts, for example "a locked shot with a faint handheld breath (not a camera move, just a hand's natural small sway)". 25 say "NOT slow motion" so actions aren't slowed down. Light gets a named source, such as "the cold blue-white light of a computer screen as the key light on Danmei's face". How to write moves: [camera moves](camera-moves.md).

Prompt example: [`prompts/live-action-realism.en.txt`](../prompts/live-action-realism.en.txt) (Chinese [`.zh.txt`](../prompts/live-action-realism.zh.txt)).

## Where the faces come from

Industry workers told the Beijing News that faces generated from scratch tend to look unreal. So the trade uses "padding" (adjusting from one or more photos of real people) and "face blending" (mixing features from several faces), and the photos are often taken straight from social media. In the drama 《桃花簪》, a crude villain wore a makeup artist's face; after he spoke out, the character's look was replaced (reported: [Beijing News on Sina](https://finance.sina.com.cn/wm/2026-04-03/doc-inhteptm8949299.shtml) 2026-04-03).

Platforms now police this:

- Hongguo forbids highly similar faces across dramas and characters, requires every character in a drama to be clearly distinct, and bans using characters, costumes, styling or prop designs from others' works without permission (reported: [Sina Finance](https://finance.sina.com.cn/wm/2026-07-23/doc-iniivihw9404493.shtml) 2026-07-23).
- Hongguo says it has blocked, removed or fixed 43,992 works suspected of likeness infringement, 99% before publication. It admits face blending gets past some of its checks. Since 9 November, creators can upload rights documents for their AI characters in advance (reported: [IT Home on ifeng](https://tech.ifeng.com/c/8y7xmjXeKhK) 2026-11-17).
- In December 2026 the NRTA reported clearing 42,000 items of "stolen faces and voices" and set out "everything aired is reviewed, all by humans" (reported: [Yicai on Sina](https://finance.sina.cn/2026-12-02/detail-inkauhky9269729.d.html) 2026-12-02).

So a face in a live-action drama is either a real person who licensed it, or a person you designed who looks like no one, with the records kept. On HaryAI, real photos work as Seedance references. Get the person's written consent first. If a frame looks like a celebrity, Seedance may refuse it with a copyright error (see [Seedance errors](https://haryai.com/en/docs/seedance-errors#copyright)).

## Rules before release (China)

- **AI labels.** China's labelling measures for AI-generated content took effect on 1 September 2025: a visible label at the start of a video, a hidden label in the file metadata, and platforms prompt you to declare AI content when posting (official: [CAC](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) 2025-03-14).
- **Tiers.** The NRTA sorts AI micro-dramas into three tiers from 1 July 2026. Over 800,000 yuan of investment, or subjects such as politics, the military, diplomacy, ethnicity, religion or the judiciary, makes a "key" drama; 300,000 to 800,000 yuan is "regular"; under 300,000 is "other" (official, via [Xinhua](https://www.news.cn/politics/20260625/7264a728b3a54314a5e1aff934c6f585/c.html) 2026-06-25).
- **Takedowns may come without a reason.** 《菩提临世真人AI版》 went live on 31 March and topped Hongguo's chart. By 27 April it couldn't be found on Hongguo, and neither the platform nor the producer explained why (reported: [Red Star News on Sohu](https://www.sohu.com/a/1015105426_116237) 2026-04-27).

Which frames models tend to refuse, and how to fix them: [failures and moderation](failures-moderation.md).
