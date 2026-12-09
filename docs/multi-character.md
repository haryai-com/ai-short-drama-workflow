# Several characters in one shot: keeping them apart

With one person in a shot, the model only has to hold one face. With two or more, the usual problems arrive. A's hairstyle grows on B, the outfits swap. Someone meant for shot 2 turns up in shot 1. A line comes out of the wrong mouth. Two people talk, but their eyes don't meet.

All of these have one cause. The model gets several character images and a long block of text, and has to guess which words belong to whom and when each image applies. This chapter is about not making it guess. The examples come from the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)). Of its 98 distinct video prompts, a dozen or so give voice references for two or three characters at once. The busiest, prompt 093, puts five characters across three shots, and its prompt cites 9 images and 2 voices.

## One line per image, saying four things

The [Character sheets](character-sheets.md) chapter covers how to write a visual anchor. With several people, each line takes on two more jobs: the state this person is in for this clip, and the shots they appear in. Here is how a three-shot scene on the canvas (prompt 093) hands them out:

> @Jiang Liu as Jiang Liu's visual anchor … render exactly as this image; in this clip Jiang Liu is unconscious … appears only in shot 1, as part of a torso in the bottom foreground; never lying on his side.
> @deputy as the deputy's visual anchor … render exactly as this image; appears in shot 1 only.
> @Liu Hui as Liu Hui's visual anchor in normal form … render exactly as this image; appears in shot 2 only.
> @bird-dragon … appears in shot 3 only.

One line each, the state written in, the appearances fixed. Seven prompts on the canvas limit appearances with "appears only in …", all of them in multi-shot clips or transformations.

When one character has two forms, give two images and split them by time. In prompt 069 Liu Hui turns from a fused mech form back into a man:

> … as Liu Hui's visual anchor in fused form … appears only at the start of shot 1, as the form before the change.
> … as Liu Hui's visual anchor in normal form … appears only late in shot 1 and in shots 2, 3 and 4, as the form after the change.

The other way round, say who must stay out. One shot in prompt 084 says "Liu Hui must never enter the frame; he does not appear at all". Shot 1 of prompt 093 says the crab and the bird-dragon must not enter the frame. Once a reference is in the request, the model wants to use it. If this shot doesn't, say so.

## Name them once, then use only the name

On the canvas, the anchor line ties the image to a name ("@image is Dan Mei", "@image Xiaohua (high black ponytail, a '10' sticker on her left cheekbone …)"), and the actions and lines after it use only the name. Don't switch between "the girl", "she" and "the heroine". With two women in frame, the model has to guess who "she" is.

## Positions: a place in the frame and a layer of depth for each

The easiest way to write a group shot is to pin each person to a place in the frame first. Prompt 028 has three people in a dressing room, layered by depth:

- Foreground: Dan Mei lying on the floor, centre left and low in the frame, sharp.
- Mid-ground: Xiaohua, seen only from knee to waist, side-on, facing frame left, softly out of focus.
- Background: the bottom third of a door in the top right of the frame, "empty at first". Lu Xia comes in through it later and walks to Xiaohua's right.

Left and right, near and far, sharp and soft are all set, so the model won't line the three up facing the lens.

For harder blocking the canvas simply gives a picture. The first reference in prompt 035 reads:

> the blocking and path reference for the dressing room: a top-down plan of the room … Xiaohua and Lu Xia stand mid-ground right; Dan Mei enters from bottom left, passes between them and heads for the door at top right.

A top-down plan says who enters where, who they pass between and where they leave far better than a paragraph. When the blocking gets complicated, draw it.

A symmetrical group can be written as a mirror. Prompt 058 looks straight down on three attendants giving the master a manicure. Two of them kneel on either side "in mirror symmetry", and each one's actions are written as a chain that runs alongside the camera move: so far into the zoom out, so far through her task.

## Show fewer faces: not everyone needs to be fully on screen

Every extra full face is one more thing that can drift. The canvas often shows supporting characters only in part:

- Prompt 028 shows Xiaohua only from knee to waist, start to finish.
- In prompt 093 the unconscious Jiang Liu is only a blurred torso in the bottom foreground, his face out of frame.
- Prompt 032 is a 10-second locked-off shot. The foreground is a big close-up of a plush toy. Three people move behind it, out of focus, "now and then a bit of movement shows at the toy's edge", and all three speak from off screen.

That the story needs several people present doesn't mean the shot needs several clear faces. Keep the lead's face sharp. Show the others by their backs, a part of the body, soft focus or their voice, and far less can go wrong.

## Eyelines: two people talking look along one line

The old rule of live action works here too. There is an invisible line between two people, and the camera stays on one side of it (the 180-degree rule). If A is on the left looking right, B is on the right looking left, and a cut between them never makes them seem to talk back to back.

For a video model, write the rule as directions in the frame. In prompt 093 the deputy finds the invitation:

> Shot 1: … looks up towards somewhere off frame at top right … suggesting someone is there (Liu Hui stands off frame and doesn't appear in this shot) … holds the invitation out towards off frame at top right.
> Shot 2: Liu Hui's hands, in front of his chest, take the invitation passed in from the bottom right of the frame …

The person in shot 1 looks up and right and hands up and right. The person in shot 2 receives from bottom right. The eyeline and the movement match across the cut, so the audience takes it that the two face each other.

Another use is to have several people look at the same point off frame. In prompt 087 two foot soldiers sitting in the sand both gaze "at one point off frame at top right", then "turn their heads together, slowly", and end up staring at each other. Write eyelines as directions in the frame (left, right, top right, off frame). That holds better than "looking at each other".

## Who is speaking

When several people have lines, put the speaker before each line, then the voice reference, the tone and where the sound comes from. Prompt 028:

> Xiaohua (voice @Xiaohua's voice, bright and lively Mandarin, very fast, all in one breath, smiling):
> "Where did you learn your Taoist tricks? …"

> Lu Xia (a gentle, slightly tired female voice … the sound coming from the top right of the frame):
> "Xiaohua, did you scare Dan Mei onto the floor again?"

A few points:

- **One voice reference per character**, listed in the anchor block apart from the images ("@audio Xiaohua's voice").
- **For someone off screen, give the direction of the sound**: "coming from frame left", "from far off screen, with a slight echo". The audience places someone off screen by where the sound comes from.
- **Pin lines to actions**: "the moment Xiaohua starts the line '…', the door is pushed open". Then the two threads stay in order.
- **Say who stays silent**: the canvas often writes "Dan Mei says nothing throughout" or "neither of them speaks". Without it, the model may give every face a moving mouth.

Two people talking far away can be a single line (prompt 090: two character images, two voices, "the two talk far from the camera", two lines). The farther away they are, the smaller the mouths and the less lip sync can give away. Other ways to handle lip sync are in [Dialogue and lip sync](dialogue-lipsync.md).

## When people touch

Two bodies in contact is the part of a group shot most likely to fail: hands passing through bodies, two people fused together. One canvas trick is to avoid the contact. In prompt 027 a friend bursts into frame and slaps the table, startling Dan Mei so that she tips over backwards, chair and all. The prompt says outright:

> she falls because the noise startles her and her reflex throws her balance; she is not pushed; friend A's hand never touches Dan Mei or the chair

The same gag, with the cause changed from a push to a fright, and the two bodies never meet. When contact can't be avoided, break it into local movements, as in the [Action](action.md) chapter.

## Checklist

- Everyone who appears has an anchor line with their state and the shots they're in. Anyone who must not appear is kept out in words.
- Each person has one name throughout.
- Each person has a place in the frame (left or right, foreground, mid-ground or background). Complicated blocking has a top-down plan.
- Eyelines and the direction of anything handed over match across each cut.
- Every line has a speaker, a voice reference and a direction. Silent characters are marked silent.
- The number of images stays within the model's limit. Seedance 2.0 takes up to 9 images a clip; versions differ, see the [model list](https://haryai.com/models.json). With a big cast, put the place and the people in one image, or shoot the scene in several clips.

Template: [`prompts/multi-character-anchors.en.txt`](../prompts/multi-character-anchors.en.txt) (Chinese: [`.zh.txt`](../prompts/multi-character-anchors.zh.txt)).
