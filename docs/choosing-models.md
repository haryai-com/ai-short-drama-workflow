# Choosing models: which video model gets which shot

An episode has dozens of shots, and they don't all need the same model. The hook, the twist and the lead's face deserve the best model and a few tries. Transitions, empty shots and wide establishing shots get a glance from the viewer, so a cheap model does. This chapter covers what each video model on HaryAI is good for, and how to assign them by what a shot does in the story.

Prices here are only higher or lower; for the numbers see [the price table in the README](../README.md#what-it-costs). Limits such as reference counts and lengths change between versions; the [model list](https://haryai.com/models.json) has the current ones.

## The models

| Model | Resolutions | Longest clip | Official price | Good for |
|---|---|---|---|---|
| Seedance 2.5 | 480p, 720p, 1080p | 30 s | highest | finished shots; takes the most references; has Draft mode |
| Seedance 2.5 Flash | 480p, 720p | 30 s | middle | drafts, or finished shots that don't need 1080p; the same inputs as 2.5, fewer references |
| Seedance 2.0 | 480p, 720p, 1080p | 15 s | middle | the previous generation's finished shots; all of 万物生 was made on it |
| Seedance 2.0 Fast | 480p, 720p | 15 s | lower | cheap previews that look close to the final |
| Seedance 2.0 mini | 480p, 720p | 15 s | lowest | drafts, and volume where cost matters more than quality |
| Each version's Unlock | as its version | as its version | above its version | the same model with fewer content limits |
| HappyWan (Alibaba) | 480p, 720p, 1080p | 45 s | per second; at 720p below Seedance 2.5 | long takes with sound; scenes with many references; editing or extending a clip you have |

"Official price" compares the vendors' list prices. HaryAI's discount isn't the same on every model, so the price table is what you actually pay.

A model name is the vendor's own id: Seedance is `doubao-seedance-…`, and its Unlock swaps the prefix for `dreamina-`.

## Start with what the shot does

Whether a model is the right one depends on the shot's job, not on which model is newest.

- **Shots that decide whether the viewer stays**: the hook in the first seconds, a twist, the cliffhanger at the end of an episode, close-ups of the lead, key lines. A flaw here and the viewer swipes away. Use the best model and budget for a few tries.
- **Shots that carry information**: wide establishing shots, empty transition shots, walking in, opening a door. Viewers look at them for a second or two and won't notice a softer picture. Use a cheap model, and keep the first take that works.
- **The hardest shots**: several people interacting, fights, fast motion, hands up close. What makes them hard is that they may take many tries, so the total matters more than the price per second (next section).

## Who pays and who watches

The people who make a short drama count the cost per episode and per minute. The people who watch it hold a phone upright, rarely tell 720p from 1080p, and can't tell which model generation made a clip. In China's comic-drama business, [The Paper](https://www.thepaper.cn/newsDetail_forward_32114605) reported the production price per minute of an ordinary title falling several times over in less than a year, and an industry article on [Woshipm](https://www.woshipm.com/ai/6287979.html) puts about 70% of revenue into paid traffic. The cost of an episode largely decides who stays in business.

万物生 is a ready example. Its whole canvas was exported to GitHub ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)). Counting from the export:

- All 111 video generation nodes with a prompt are Seedance 2.0.
- 56 of them are 1080p, 46 are 720p and 9 are 480p.
- 27 generated clips feed an upscale node that makes most of them 1080p at 60 fps, and 10 of those were made at 720p.

So a drama with over 100 million views was made on the previous model generation, with many shots generated at 720p and sharpened by an upscaler. At the least, the model version and the generation resolution didn't stop it from taking off.

Looking only at the price per second goes wrong too. What a shot really costs is price per second × seconds × the number of generations. If the cheap model needs five tries at a hard shot and the expensive one gets it in one, the expensive one is cheaper. The test is simple: try a hard shot once or twice on the cheap model; if the action and the people come out right, keep it. If it keeps missing, move up a tier instead of rolling the dice again on the same model.

## One model per scene

Models differ in texture, colour and how they draw faces. Cut a 2.5 shot next to a mini shot in the same scene and the jump can show. The steadier way is to pick a model per scene: an important scene is all 2.5, a transitional one all on a cheaper model.

A version's Unlock is the same model as the regular one with different content limits, so mixing the two in a scene is fine.

## When to use Unlock

Unlock is the same version with fewer content limits, at a higher price. It fixes one problem: a shot refused by content moderation (the error says `may contain sensitive information`). Fights, horror and intimate scenes in a short drama are the likeliest to hit it.

So there's no need to make the whole series on Unlock. Shoot on the regular model, and resubmit only the refused shots on the same version's Unlock. A failed task costs nothing (see [Failures and moderation](failures-moderation.md)).

Two things Unlock doesn't help with, and isn't needed for:

- **Real-person photos as references.** Seedance's official docs don't describe the path that makes real photos work (whitelisted channels and the asset library), but through HaryAI's channels the regular Seedance models take real photos as reference images. We tested it in November 2026; no Unlock needed.
- **Copyright.** A result that looks like a famous character or brand, or generated audio with a protected song in it, is refused on Unlock too.

## When to use HappyWan

HappyWan is Alibaba's video model, and the split with Seedance is clear:

- **A take longer than Seedance makes.** It runs up to 45 seconds in one take, with sound. A whole conversation, or a long shot you don't want to cut, needs fewer joins.
- **A scene with a lot of references.** With many characters and props, and each character's voice, it takes more reference images than even Seedance 2.5, and no fewer reference videos or audio clips (the counts per version are in the [model list](https://haryai.com/models.json)).
- **A clip you have that needs one change, or needs to continue.** It has its own edit and extend modes; see [Editing and extending video](video-editing.md).

Two things to know: it doesn't rewrite your prompt, so it films exactly what you write, and the prompt has to be complete; and, as with Seedance, one task takes either a first and last frame or references, not both.

HaryAI's [anime series page](https://haryai.com/en/ai-anime?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow) makes its finished shots on HappyWan.

## What cheap models are for

Flash, Fast and mini at 480p are cheap enough to check the action, the blocking and the timing first. They don't show how the final model renders the look: a mini clip is not what 2.5 will give you. To film the final on 2.5 and see its look cheaply first, use 2.5's own Draft mode. How to combine the two: see [Cost](cost.md).

## When to change models

- A shot keeps missing on the current model after you've already changed the prompt and the references: move up a tier.
- Two models give a shot that looks the same on a phone: use the cheaper one for shots like it from now on.
- A new model comes out: take the two or three hardest shots of the last episode, run them on it with the same prompts and references, then decide. Don't switch the whole series because it's new; switching halfway through a series makes episodes look different from each other.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) reads the model list each time, picks by each model's use and current price, tells you which one, why and what it costs, and generates only after you confirm.
