# Overseas dramas: dubbing, subtitles and localisation

> This chapter is a first draft; field notes are welcome in the issues.

A short drama for audiences abroad runs on the same process as one for China. The hard part is language and culture. Take a Chinese drama, translate it and add an English dub, and viewers know at once it came from elsewhere: the lips don't match, the lines sound translated, the shop signs are in Chinese, and people don't react the way locals do. AI offers a choice that didn't exist before. Instead of shooting a Chinese version and translating it, you can generate in the target language from the start, so the characters speak English, Spanish or Japanese themselves.

This chapter is about choosing between the two routes, generating in the target language or localising a finished version, and what to watch on each.

## How overseas short dramas are watched

Vertical drama apps abroad look much like the Chinese ones. ReelShort's App Store listing says episodes run about 1 to 2 minutes; TheWrap and CNBC reported about 90 seconds in 2025. Vertical 9:16, a hook every episode, later episodes unlocked by paying. The rhythm logic is the same as at home: grab people at the start, stop on a cliffhanger (see [Edit rhythm](edit-rhythm.md)).

What really differs is the audience. They can hear whether a native speaker wrote the lines, and see whether the people, homes and streets are theirs.

## Two routes: generate, or localise afterwards

| | Generate in the target language | Make one version, then dub and subtitle |
|---|---|---|
| Lips | Voice and picture come together, so the lips match | A new language means the lips don't match: use an outside lip-sync tool, or live with it |
| Line timing | Shots are sized to the lines in that language | Translated lines run longer or shorter and may not fit the shot |
| Several languages | Every speaking shot is generated again per language | The picture is made once; each language adds a dub and subtitles |
| Suits | One main market; live action; dialogue-heavy, close-up scenes | Many markets at once; anime; scenes carried by picture and music |

The deciding question is how much the lips matter. Live action is full of close-ups and viewers watch mouths, so a dub that misses the lips stands out. Anime audiences are used to dubbed animation and far more forgiving (see [Anime dramas](anime-drama.md)). So a live-action drama aimed at one market is safer generated in that language, and an anime drama going into many languages is cheaper localised.

You can mix them: generate in the main market's language, and dub and subtitle that version for the others.

## Generating: the language goes in the prompt

What language and accent the video model speaks is written in the prompt. In the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`), 6 prompts ask for the Tianjin dialect ("所有对白天津话发音", all dialogue in Tianjin dialect), 7 mention Cantonese, some say "所有对白Mandarin Chinese普通话邵氏配音腔" (all dialogue in Mandarin, Shaw Brothers dubbing style), and some say the opposite, "NOT普通话发音(用低沉沙哑男声)" (not Mandarin pronunciation; a low, rough male voice). A foreign language is written the same way as a dialect: put the lines in quotes in the target language, then add a sentence saying what language and accent all dialogue is in.

Things to watch:

- **Have a native speaker write the lines, or at least revise them.** The model can say English naturally, but if the lines were translated word for word from Chinese, they sound translated however well they're spoken. Best is a script written in the target language; next best, a native speaker goes through every line before generation.
- **Name the accent.** Viewers hear American, British and Australian accents. Write the accent of the market. If it comes out wrong, change the prompt and generate again; that's easier than fixing it after.
- **Try one line first.** Before the real run, make one speaking shot at 480p and check language, accent and pace before rolling out.
- **Fix each character's voice.** Give each character a voice sample in the target language as an audio reference, and the voice holds across the series (see [Voices](voices.md)).

Prompt example: [`prompts/overseas-dialogue.en.txt`](../prompts/overseas-dialogue.en.txt) (Chinese: [`.zh.txt`](../prompts/overseas-dialogue.zh.txt)).

## Localising: start from a clean version

On this route, keep these when the episode is finished (see [Sound after generation](post-sound-subtitles.md)):

- **A clean cut with no burned-in subtitles.** With subtitles burned in, the new ones go on top, which looks bad and covers the picture.
- **Dialogue, effects and music as separate tracks.** A new language replaces only the dialogue track; effects and music stay. Without separate tracks, the whole series' sound has to be rebuilt.
- **A timed subtitle file.** Translation starts from it, so nothing has to be retimed.

Dubbing and lip sync use outside tools; HaryAI doesn't sell them. The dub voice has to fit the character: if the picture shows a twenty-year-old woman, the voice can't be middle-aged.

Watch reading speed in subtitle translation. The same line is usually longer in English subtitles than in Chinese. If it doesn't fit on one line it has to split, and then viewers have to read faster. Where subtitles can't keep up, translate more loosely and shorter rather than leave viewers unable to finish reading.

## The picture needs localising too

Beyond language, the picture also gives away where a drama came from:

- **Text in the picture.** Signs, phone screens, papers and packaging often come out in Chinese or as gibberish. Write "all signs and screen text are in English" in the prompt, keep text out of the main subject, or composite it in post. Any text that must be read is done in post.
- **People.** Design the character sheets for the audience of the market. On HaryAI, real people's photos work as Seedance references, so a local actor's photo can be the base of a sheet. Get that person's consent before using their face.
- **Places and props.** House styles, streets, cars (which side the wheel is on), money, power sockets, tableware. The set pictures themselves should look local (see [Sets, props and palette](sets-props-palette.md)).
- **How people react.** Greetings, arguments and affection differ a lot between cultures. Have a native speaker read the script at the script stage. That's far cheaper than fixing it after generation.

## Genres and platform rules

On genre, don't assume what works in China works abroad. Look at what tops the short-drama apps in your market. Press coverage of apps like ReelShort often mentions werewolves, billionaire romance, revenge and mafia romance, but every market differs; go by the charts you see yourself.

On platform rules: AI-generated ads on TikTok need "This ad contains AI-generated content" turned on, and YouTube also asks creators to label realistic synthetic content. Mind the music rights: YouTube's rights matching recognises protected music, so use music cleared for commercial use, or none (see [Sound after generation](post-sound-subtitles.md)).
