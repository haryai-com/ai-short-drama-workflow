# Overseas dramas: language, voices and platform rules

AI short dramas for audiences outside China follow the same process as domestic ones. The hard parts are language and platforms. This chapter rests on public reporting about overseas AI dramas and on the platforms' published rules. We found no first-hand account of which voices or lip-sync any overseas hit used, so that part is reasoning, and marked as such.

## What overseas AI drama looks like now

| Fact | Source |
|---|---|
| Share of AI titles among new releases on the leading micro-drama apps outside China: 3% in Q1 2026, 28% in Q2, about two-thirds in Q3 (Owl & Co, 20 platforms) | Reported: [The Hollywood Reporter on Yahoo](https://www.yahoo.com/entertainment/tv/articles/two-thirds-microdramas-released-latest-140000917.html) 2026-10-20 |
| The best-performing AI title in Q3 was ReelShort's *The Great and Powerful Genie*. But on ReelShort, live-action titles were more likely than AI titles to still be in the top 10% by views 30 days after release | Reported: same |
| *Genie* is an AI-animated remake of ReelShort's own live-action *Djinn Under Contract*, keeping most of the script, released 54 days later. The original drew 68.7 million views in its first 30 days, the AI version 133.9 million. Owl & Co counted 87 such remakes on ReelShort and DramaBox in Q3 | Unverified: [Lab Thoughts (Substack, citing Owl & Co)](https://labthoughts.substack.com/p/when-a-microdrama-gets-a-second-version) 2026-10-22 |
| A 10-day live-action micro-drama shoot in the US costs $100,000 to $250,000; AI costs $60,000 to $100,000. Live-action titles on ReelShort, DramaBox and DramaWave fell nearly 70% from July to November | Reported: [TheWrap on Yahoo](https://www.yahoo.com/entertainment/tv/articles/microdrama-gold-rush-already-over-140000979.html) 2026-12-09 |
| *Fruit Love Island*: an anonymous account's vertical AI series in English, using generative AI for visuals, voices and script, parodying the reality show *Love Island*. From 13 March 2026 on TikTok and YouTube, 28 episodes of 2 to 4 minutes, over 3 million followers in nine days | Reported: [Wikipedia (citing CNN, WSJ, BBC and others)](https://en.wikipedia.org/wiki/Fruit_Love_Island) |
| A Changsha company remade a hit Chinese short drama as an AI drama for overseas, launched English, Spanish and Portuguese versions together, reached fifth on an overseas AI short-drama daily chart and earned nearly a million yuan in two months | Reported: [Xinhua via 21jingji](https://m.21jingji.com/article/20261110/herald/142848f44e2e98ffad9758c29776369e.html) 2026-11-10 |
| Same report: the Malanshan AI dubbing and subtitle platform covers over 40 languages, cut subtitle translation of 120 minutes from at least 3 days to 4 to 5 hours, and had translated and dubbed 16,000 short-drama runs by October | Reported: same |

Together these show two ways of working:

- **Make it in the target language.** *Fruit Love Island* was English from the start, with lines, voices and picture generated together. ReelShort's *Genie* took an English script that had already worked and remade it as AI.
- **Adapt a Chinese drama, then spread it across languages.** The Changsha company made the AI version first, then released three languages at once, with translation and dubbing done on an AI platform.

One more thing worth keeping in mind: AI titles are now most new releases, yet on ReelShort live-action titles stay near the top longer. AI lowers the cost of making a drama. How long people keep watching still depends on the drama.

## Choosing a route (reasoning)

This table is worked out from how the tools behave. No team has published comparison data:

| | Generate in the target language | Make one version, then dub and subtitle |
|---|---|---|
| Lips | Voice and picture come out together, so the lips match | After a language change the lips don't match; use an outside lip-sync tool, or accept it |
| Several languages | Regenerate every speaking shot per language | Picture made once; each language adds one dub and one subtitle file |
| Better for | One main market; photoreal dramas with close-up dialogue | Many markets at once; animated styles; little dialogue |

The routes can be mixed: generate for the main market, dub and subtitle for the rest. HaryAI doesn't sell lip-sync or dubbing, so those use outside tools.

## Generating directly: put the language in the prompt

The language and accent the video model speaks in are set in the prompt. The 万物生 canvas (the `sources/neowow-wanwusheng` export in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)) sets dialects in a way you can reuse: 6 prompts ask for Tianjin dialect ("all dialogue in Tianjin pronunciation"), 7 mention Cantonese, and some say "all dialogue Mandarin Chinese, in the Shaw Brothers dubbing voice". A foreign language works the same way: write the lines in that language in quotes, then one sentence on the accent for all dialogue. The lines themselves should be written or revised by a native speaker; a literal translation sounds translated however well it's spoken. Before the real run, test one speaking shot at 480p and listen to the language, accent and pace.

Prompt example: [`prompts/overseas-dialogue.en.txt`](../prompts/overseas-dialogue.en.txt) (Chinese [`.zh.txt`](../prompts/overseas-dialogue.zh.txt)).

## Localising afterwards: start from a clean master

If you go the dub-and-subtitle route, keep these when you finish the edit: a clean master with no burned-in subtitles, separate tracks for dialogue, effects and music, and a timed subtitle file. A new language replaces only the dialogue track (see [post: sound and subtitles](post-sound-subtitles.md)). Signs, screens and packaging in the frame often come out in Chinese or as gibberish; any text that must be read goes in during post.

## Platform rules

- **YouTube**: disclose AI-generated or altered content that looks realistic. Clearly unrealistic or animated content, and AI used only for scripts or captions, needs no disclosure. For animated AI content the label appears in the expanded description (official: [YouTube Help](https://support.google.com/youtube/answer/14328491?hl=en)).
- **TikTok**: the Community Guidelines require a label on AI content showing "realistic-looking scenes or people"; unlabelled content may be removed, restricted or labelled by TikTok (official: [TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity), version effective 2026-09-24).
- **Originality**: after *Fruit Love Island* took off, a creator said publicly it copied her series *How Different Fruits Act* (reported: [TODAY on Yahoo](https://www.yahoo.com/entertainment/articles/black-creator-says-ai-fruit-164743401.html) 2026-04-06). An AI version of someone else's idea gets called out abroad too.

We found no published rules on how apps like ReelShort or DramaBox want AI content labelled.
