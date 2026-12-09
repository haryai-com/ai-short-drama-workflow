# Story-driven product ads: a small story in a few seconds

> This chapter is a first draft; field notes are welcome in the issues.

Product ads with a story, and creator-style talking ads (UGC ads), use the same methods as short dramas: character sheets, first frames, dialogue, editing. But the goal is completely different. A drama wants viewers to watch the next episode. An ad wants them to remember one product within a few seconds and tap through. The story is a means; the product is the lead.

This chapter covers where story ads differ from dramas: how to fit a story into 15 to 30 seconds, how to keep the product exact, why the picture should look less like a film, and how to test which opening works.

## Length: short enough for a single turn

HaryAI's [AI UGC ads page](https://haryai.com/en/ai-ugc-ads) budgets a vertical ad of 10 to 30 seconds in 5-second shots. The public sources behind it: TikTok's 2021 auction-ads study recommends 21 to 34 seconds for most ads and says a strong one tells its story in 15 or less; inBeat's look at about 6 million UGC videos found organic engagement peaks at 15 to 30 seconds.

15 to 30 seconds is three to six shots. A drama episode has a full arc. An ad has room for one turn:

1. **The hook (first 1 to 2 seconds):** a question, an odd line, a picture that makes people stop. That's when they decide to scroll on or not.
2. **The turn:** the product appears and things change because of it.
3. **The result and the ask:** how things are better, and one line that sends people to buy.

At the script stage, cut every shot that doesn't serve those three. Backstory, cause and effect, a second conflict: none of it fits in an ad.

## The product is the lead and must not change

In a drama the faces must stay the same. In an ad the product must stay the same, and match the real thing exactly. If people tap through and the product differs from the video, the ad was wasted and may draw complaints.

- **First frames from real product photos.** Start from a photo of the creator and one of the product, and make the creator holding the product, vertical, as each shot's first frame. With the real product in the first frame, the model mostly holds its look. One task takes either a first frame or reference images, not both. When you use references instead of a first frame, the multi-angle product reference is the product layout in [Character sheets](character-sheets.md).
- **Small text and fingers go wrong most.** Small print on the pack, the logo, and the fingers around the product fail most often. Keep the label big and facing the camera, or cut to a real product photo for that second.
- **Check the product frame by frame before every ad runs.** Is the logo right, the colour right, nothing that the real product doesn't have?

## Shot like a phone, not like a film

Here it's the opposite of drama. Work like 万物生 aims for film: grain, widescreen, careful lighting. A UGC ad wants to look like someone shot it on their phone. People are wary of ads, and the more it looks like a real person sharing, the less it looks like an ad.

So write the phone into the prompt: held at arm's length, swaying a little, in daylight. A camera that never moves gives the video away. Use real everyday places (a bedroom, a kitchen, a car), not a studio.

## Dialogue: one person, one line, to camera

Most UGC ads are one person talking to camera, with voice and lips generated with the picture. What works:

- **Every line in double quotes in the prompt.** One short sentence per 5-second shot, one person facing the camera. Long lines make the lips drift.
- **Budget more retakes for talking shots.** Lips and hands slip more often than in other videos. The public experience HaryAI found: three to five generations per usable talking shot.
- **Say the hook out loud and show it on screen.** Some people scroll with the sound off, so the opening line also appears as text. Add it in post; don't ask the video model to write text (see [Sound after generation](post-sound-subtitles.md)).

HaryAI posted an ad of its own: 12 seconds, one generation with the voices, at 480p, no separate shots. A short ad doesn't need many cuts. One creator talking from start to finish is enough if the opening grabs.

Prompt example: [`prompts/ugc-story-ad.en.txt`](../prompts/ugc-story-ad.en.txt) (Chinese: [`.zh.txt`](../prompts/ugc-story-ad.zh.txt)).

## The opening is worth many tries

In an ad, the opening matters most, so that's where the money goes:

1. From the product page, have a model write 10 openings and keep the 5 you'd stop scrolling for.
2. At 480p, try those 5 for the first shot and two takes of each other shot. Listen to the lines and watch the lips.
3. To test in ads, make two or three openings at 720p and keep the rest of the ad exactly the same. The results then reflect only the opening, and each extra opening costs one short shot.

Before a test, write down what you'll look at and how much each opening gets before you stop. If there's no clear winner at that line, try a new batch of openings rather than keep adding money and waiting.

For a new product, keep the script structure and have a cheap model rewrite the lines and prompts in bulk.

## Rules

- **AI labels.** TikTok's ad policy asks you to turn on "This ad contains AI-generated content" when you create the ad. In China, AI video has had to be labelled since September 2025, and Douyin and Xiaohongshu have a setting for it.
- **Real faces.** On HaryAI, real people's photos work as references. Get the creator's permission before their face goes into an ad.
- **Product claims.** What the ad says the product does has to be true. The advertiser answers for the claims; an AI actor saying them changes nothing.

## With an agent

Every step has an API, so an agent or a script can make ads in bulk from a product sheet: a first frame, openings, tries and the final for each product. The [HaryAI plugin](https://github.com/haryai-com/plugins) handles the image and video parts.
