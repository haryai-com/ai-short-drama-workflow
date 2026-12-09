# Shot prompts: what goes in a video prompt, and in what order

A video model makes the picture, the action, the camera and the sound in one go. The prompt answers a few questions for it: who is in the frame, where, and what they look like; what happens, in order, over these seconds; where the camera is and how it moves; what we hear; and what must not happen. What things look like is mostly the job of the reference images (see [Character sheets](character-sheets.md)). The rest is words.

This chapter first counts every video prompt on the 万物生 canvas to see how a real hit was written, then takes four typical ones apart.

## The numbers

万物生 (Wan Wu Sheng) is an AI comic drama with over 100 million views. Its whole canvas was exported to GitHub ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`). It has 111 video nodes with prompts, all made with Seedance 2.0. Thirteen are copies of the same text, which leaves 98 distinct prompts.

| What | Count |
|---|---|
| Aspect ratio | of 111: 105 at 16:9, 4 at 21:9, 2 at 4:3 |
| Length of clip | 50 at 15 seconds, the most 2.0 allows; the rest 4 to 14 |
| Length of prompt (98) | median about 2,750 characters, longest 7,404; 16 under 300 |
| Density | long prompts: a median of about 220 characters per second of video |
| Sound effects written out | 69 of 98 |
| Spoken lines | about 43 |
| "Don't" or "no" constraints | 52, and 40 of them say "no subtitles" |
| Last frame described | 19 |

The character counts mix Chinese with English terms, so read them as orders of magnitude.

The spread is wide: 16 prompts are a sentence or two, and nearly all of the other 82 run past a thousand characters. Both are right. How long a prompt should be depends on what is controlling the shot.

## Length follows control

The export labels each prompt by what carries the control. Of the 111, 85 are carried by the words, 17 edit an existing video, 3 are driven by audio, 6 are mixed. The short prompts almost all belong to the last three:

- **Editing a video you have**: "Replace the compass in the heroine's hands in the video with @compass. Change nothing else." The picture, action and camera are already in the video. The words only say what to change.
- **Driven by sound**: two character images, two voice references, two lines of dialogue, all in one line (the fourth example below).
- **Driven by a storyboard**: "Make a video from the nine-panel grid." "Make a colour video from storyboard @board. Live action. @image is the heroine's look." The composition and the order are in the storyboard.

The test is simple. Whatever a reference already decides, writing it again in words at best repeats it and at worst contradicts it. Write long only when the words are the only source. For making storyboards see [Storyboard](storyboard.md), for reference videos see [Reference video](reference-video.md).

## The shape of a long prompt

The 82 long prompts fall into families: 23 cut the timeline by seconds ("[0-2 s]"), 15 by segments or phases, 30 use a later house template that opens with "[STYLE LOCK]" (median over five thousand characters), and the rest number their shots or follow a storyboard. The families differ, but the order is nearly always the same:

1. **One summary line**: the length, one take or several shots with hard cuts, the overall style. For example "10-second one-take video, … 35mm Kodak Vision3 film grain, anamorphic widescreen 16:9."
2. **What each reference is for**: one line per image, saying what it locks, how this clip differs from it, and which shots it appears in.
3. **Space**: where things are and which way they move. A chase says all vehicles and creatures move the same way, into the depth of the frame.
4. **Timeline**: for each beat, the camera (shot size, lens, position), the picture, the action and the sound.
5. **Sound design**: ambience, action effects, how lines are spoken.
6. **Constraints**: rules against the things most likely to go wrong in this clip, then a list of NOTs.
7. **Last frame**: what the final frame looks like, so the next clip can pick up from it (see [Continuity](continuity.md)).

There are four ways to cut the timeline. Choose by the kind of shot:

| Cut by | On the canvas | Good for |
|---|---|---|
| Seconds | [0-2 s] [2-4 s] … | a clear chain of actions, each at a set time |
| Shots | Shot 1 … hard cut. Shot 2 … | a clip with several camera set-ups |
| Segments | [Segment 1] [Segment 2], split at the lines | dialogue, where the lines set the pace |
| Beats | "timeline without seconds, moving on the beat" | a music reference, footsteps landing on the beat |

The last appears in only three prompts, all with an audio reference and the instruction that her footsteps follow the beat of audio 1. The timing already belongs to the music. Writing seconds as well would fight it.

Nearly every prompt writes sound, but few let the model make music: 47 mention BGM, and most say "no BGM" or "white noise as the BGM". Music is decided with the edit and is easier to change there (see [Post: sound and subtitles](post-sound-subtitles.md)).

## Four prompts taken apart

### 1. Waking up: a 10-second one-take, one beat every 2 seconds

Prompt 001. After the summary and the scene anchor come five two-second slots:

- 0 to 2 s: the empty wall above the bed, only the hum of a computer fan and the LED strip.
- 2 to 4 s: the heroine sits bolt upright into frame from the bottom edge, half asleep, hair sticking up.
- 4 to 6 s: she digs a phone out of the duvet and its light falls on half her face.
- 6 to 8 s: she is startled by what she reads, written as "a real person's start (not the exaggerated acting of TV drama)", with a sharp intake of breath.
- 8 to 10 s: she scrambles out of bed, and "halfway through getting out of bed the picture cuts hard to black (the action isn't finished, leaving a hook for the next clip)".

The camera is written once, in its own section: fixed by the bed with a slight handheld breath, and "all visual change is driven by her action and emotion".

Three things to take from it. Each beat has one main action. The acting is written as small visible reactions, with one "not this" to separate it from the overdone version. The ending is designed: the cut comes mid-action, so the next clip starts in the middle of the movement.

### 2. Morning routine: three hard cuts, timed by sound

Prompt 003. Its summary says "7-second one-take, 3 hard cuts", yet the timeline runs to second 9 and the node is set to 10 seconds. The summary contradicts itself (a one-take with cuts) and its number doesn't match the timeline. This one came out fine, but that is luck: when sentences contradict each other, you can't know in advance which one the model will follow.

Its real lessons are two sections:

> [Key sound effects, must be generated] … the three main sounds "swish / thud / click" form the rhythmic skeleton of the clip.

> [Rhythm] Fast, slow, fast. … The one second where she steadies herself in the middle is the pause.

Each sound is pinned to one moment of action (the curtains opening, the landing, the light switch), which gives the model a hold on time. "Fast, slow, fast" does more than describing each beat in finer detail.

### 3. Desert chase: five shots, one rule per failure

Prompt 072, 7,404 characters, the longest on the canvas. It opens with an English style block, then six references: the hero, the ship, the villain, the pursuing sand skiffs, the colour card and a storyboard. The storyboard line is careful:

> the 5 shots follow the storyboard's 5 panels in order, but the storyboard is a composition reference only; never take its pencil-sketch look

Each of the five shots has three parts: camera (shot size, lens, where the camera is), picture and sound. Then come five "iron rules": the speed of the ship's legs, the skiffs' pursuit, the direction of movement, who is who, and style. A list of NOTs closes it.

Each rule is aimed at one specific failure: the nine-legged ship looking like it's strolling, the skiffs vanishing or overtaking, the diving villain turning and flying away, the storyboard's pencil lines leaking into the picture. There is no generic "low quality, deformed". The canvas keeps only the version that succeeded, so we can't see the failed takes, but the wording shows each rule was written against one problem.

The same canvas has prompt 075: 5 seconds, 668 characters, word for word the fourth shot of 072. When one shot of a multi-shot clip needs to exist on its own, cut its paragraph out and generate it alone. There's no need to rewrite it.

### 4. Two people talking far away: one line is enough

Prompt 090, 244 characters:

> @Liu image is Liu Hui, his voice is @Liu voice; @deputy image is the deputy, her voice is @deputy voice. The two talk far from the camera. White noise as the BGM throughout. Deputy: "…" Liu Hui: "…"

The look comes from the images, the voices from the audio, the lines sit in quotes with the speaker's name in front. With the two far away, the mouths are small and lip sync asks less. This shot doesn't need two thousand characters.

## Checking your own prompt

- **Can every sentence be filmed?** Write only what can be seen or heard. Even mood on the canvas comes down to behaviour: "cold face, no expression, chin slightly up, eyes straight at the lens".
- **Does each beat have one main action?** For things at the same time, say which comes first, or pin it to a line: "the moment Xiaohua starts the line '…', the door is pushed open".
- **Does it fit the length?** The usual density on the canvas is one beat every one to three seconds. Twenty actions in 15 seconds means the model picks a few or rushes them all.
- **Do the summary and the timeline agree?** If it says one take, no hard cuts later. The seconds add up to the length.
- **Which failure is each constraint for?** Make one version, see what goes wrong, then write that rule. Twenty "don'ts" from the start bury the few that matter.
- **Should you name directors and films?** On the canvas, 75 prompts name a director or cinematographer such as Wong Kar-wai or Christopher Doyle, and 70 succeeded; 47 name films (Chungking Express, Mad Max and so on), and 43 succeeded. Seedance does refuse results it judges too close to someone else's work. When that happens, remove film titles, character names and brands first (see [Why a Seedance video failed](https://haryai.com/en/docs/seedance-errors)).

## Length and continuing a shot

A Seedance 2.0 clip runs at most 15 seconds and a 2.5 clip at most 30. The limits on length and references per version are in the [model list](https://haryai.com/models.json). Set the length in the request's parameters, not only in the prompt. To start the next clip on this clip's last frame, submit with `return_last_frame` and use the frame you get back as the next clip's first frame.

Skeleton: [`prompts/shot-prompts-skeleton.en.txt`](../prompts/shot-prompts-skeleton.en.txt) (Chinese: [`.zh.txt`](../prompts/shot-prompts-skeleton.zh.txt)). It just puts the seven sections above in order. Delete the ones a shot doesn't need.
