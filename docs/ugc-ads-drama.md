# Story-driven product ads: the story works for the product

Short product videos with a story use the same short-drama methods: character sheets, first frames, dialogue, edit. The goal is different. A drama wants you to watch the next episode. An ad wants you to remember one thing and buy it. This chapter rests on three AI ads whose making was reported in public. Where the reports say nothing, we mark the practice as our own.

## How three ads were made

| Ad | What was reported | Source |
|---|---|---|
| 《雪山救狐》 (*Saving a Fox on the Snow Mountain*), by a spiced-duck shop in Guizhou | Made in-house by 4 people with off-the-shelf AI short-video apps, about 5 hours per video. First posted on the shop's Xiaohongshu on 27 February 2026. Shaw Brothers film look. It flips the "grateful fox" folk tale: "Did you once save a fox on a snowy mountain?" "I'm not the fox. I'm that spiced duck!" | Reported: [Jimu News on Sina](https://finance.sina.com.cn/wm/2026-03-25/doc-inhsffcs6745598.shtml) 2026-03-25 |
| Same, afterwards | 200,000+ plays on Xiaohongshu; over 30 million after it was reposted to Douyin. Five episodes plus extras, behind-the-scenes and an MV, over 50 million across platforms. Online and in-store sales up 70% to 75% | Reported: [Sina Finance repost](https://finance.sina.com.cn/jjxw/2026-04-30/doc-inhwewsw6599014.shtml) 2026-04-30 |
| Kalshi's 30-second spot in Game 3 of the 2025 NBA Finals | The client gave a list of markets to cover (NBA, eggs, hurricanes, aliens). The director pitched "unhinged street interviews": a string of absurd characters each shout one specific bet. One person, two days. AI turned the script into prompts, each prompt re-describing the setting, character and tone from scratch. About 300 to 400 generations for 15 usable clips | Official: [director PJ Accetturo's write-up](https://pjace.beehiiv.com/p/i-can-t-believe-disney-allowed-us-to-run-this-ai-ad-during-the-nba-finals-f77e73388ab4ca62) 2025-06-11 |
| Same | A Kalshi spokesperson: idea to live ad in three days, roughly $2,000; production companies had quoted six or seven figures | Reported: [Business Insider via AOL](https://www.aol.com/chaotic-kalshi-ad-during-nba-173937695.html) 2025-06-13 |
| Coca-Cola's 2024 AI holiday ad | Made by three AI studios with four generative models. Over 56 million views on social media, and widely called "soulless", aimed at the brand replacing artists with AI | Reported: [NBC News](https://www.nbcnews.com/tech/innovation/coca-cola-causes-controversy-ai-made-ad-rcna180665) 2024-11-18 |

## What these ads have in common

**The product sits at the turn of the story.** In 《雪山救狐》 the twist is the product's name: viewers expect a grateful fox, and the last line reveals the duck. In the Kalshi ad, the bet each character shouts is the product. Neither ad tells a story and then introduces the product. The product is the punchline.

**The hook borrows something viewers already know.** The grateful fox is a stock tale. The team got the idea from an AI fox video on Douyin and asked: "It's a repayment story anyway, so why not flip it?" (reported: [Shandian News on NetEase](https://www.163.com/dy/article/KPBKK4B20514CFC7.html) 2026-03-31). Kalshi borrowed a game trailer's look and the street-interview format. When viewers recognise the form, all their attention goes to the twist.

**Funny beats pretty.** Kalshi's director writes that comedy writing was the most valuable skill behind the ad. 《雪山救狐》 spread on one reversal gag too.

**The bigger the brand, the more "it's AI" becomes the story.** Coverage of the small shop's video talks about novelty and sales. Coverage of Coca-Cola's talks about replacing people. Before you make an ad, think about how your audience will take "this was made with AI".

**Usable shots are picked, not made once.** 300 to 400 generations for 15 clips is the ratio of an experienced director. Budget for many retakes.

## Keeping the product exact (our practice)

None of these three had a real product to reproduce: the duck is a generated character, Kalshi sells bets, Coca-Cola's trucks are brand imagery. When you sell a real item, what people see after clicking must match the video. We found no public case on this, so what follows is our own practice:

- **Use a real product photo in the first frame.** Prepare a photo of the person and of the product, generate a vertical image of the person holding the product, and use it as the shot's first frame. A first frame and reference images can't go in the same task. If you use references instead, see the product layout in [character sheets](character-sheets.md).
- **Small print, logos and the fingers holding the product go wrong most.** Keep the label large and facing the camera. If it still fails, cut to real product footage for that second. Check the product frame by frame before release.

Prompt example: [`prompts/ugc-story-ad.en.txt`](../prompts/ugc-story-ad.en.txt) (Chinese [`.zh.txt`](../prompts/ugc-story-ad.zh.txt)).

## Compliance

- **AI labels.** China's labelling measures took effect on 1 September 2025: a visible label at the start of a video, and platforms prompt you to declare AI content when posting (official: [CAC](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm)). TikTok's Community Guidelines require labels on AI content showing realistic-looking scenes or people (official: [TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity)). For AI in paid TikTok ads, follow what Ads Manager says at the time.
- **Real faces.** On HaryAI, real photos work as references. Get written consent from anyone whose face is in your ad (how platforms check likeness: [live-action dramas](live-action-drama.md)).
- **Claims.** What the ad says the product does must be true. An AI presenter doesn't change who is responsible.

## With an agent

Every step has an API, so an agent or a script can go from a product sheet to first frames, hooks and test takes in bulk. The [HaryAI plugin](https://github.com/haryai-com/plugins) handles the image and video steps.
