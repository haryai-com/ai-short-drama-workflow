# Action: breaking a move into contact, force and result

The usual fault of an AI fight is that it floats. A punch swings and the other person falls for no visible reason. A sword hits a body with no weight behind it. Two people tangle until you can't tell whose hand is whose. A second kind of problem comes from moderation: a blade touches a body, blood appears, and the task fails.

Both have the same fix. Instead of "the two fight fiercely", break each move into small things a model can draw: which part of whose body moves, what it touches, how hard, and what changes as a result, in the other person and in everything around them. This chapter shows how, using the action scenes on the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)).

## One move in four steps

Animation calls it anticipation, action and follow-through. Fight choreography calls it the set, the strike and where it lands. For a video model, write four steps:

| Step | What to write | On the canvas |
|---|---|---|
| Wind-up | how the body loads before the effort | "a deep loaded crouch, knees bent … centre of gravity sinking, back tipped slightly forward" (087) |
| Action | which part moves, which way, how fast | "both feet suddenly push off the ground with explosive force" (087) |
| Contact | where it touches, at what moment | "Liu Hui's hand and the woman's hand grip the same stretch of rope at the same moment, briefly" (096) |
| Result | how the other person, the props, the ground and the camera react | "the reaction force pulls her forward slightly, with a sharp gasp … her red ribbon headdress flicks with the reaction force" (096) |

A shot that floats is usually missing the first and the last step. Without a wind-up, the movement comes from nowhere. Without a result, the force has nowhere to go.

## Put the force on something you can see

A model can't draw "force". It can draw what force changes. On the canvas, weight is almost always written into the surroundings:

- **The ground**: in 096, Liu Hui, dragged along by a rope, "drags two continuous braking furrows through the sand with his heels". In 107 the opponent who blocks "has his feet pushed back through the sand, leaving skid marks".
- **Props**: in 003, the girl stumbles and grabs a gaming chair, and "the chair is pushed back about 30 cm by her weight, the castors roll across the floor, and the chair spins half a turn with the momentum before it stops".
- **Cloth and hair**: in 096 the woman's headdress "flicks with the reaction force". In 107 "the coat spreads fully behind her at the peak of the move".
- **Dust and debris**: in 072 the deputy lands and "a ring of dust bursts up from the ground around her … the impact visible at the moment of landing". In 087, as he leaps, "the sand under his feet explodes".
- **The camera**: in 087, at the leap, "the camera is shaken by the blast of the sand THOOM" (see [Camera moves](camera-moves.md)).
- **Sound**: every contact gets a sound, and the prompt says which sound: "the dull boom of a heavy metal strike plus the crisp crackle of sparks" (107), "a dull thud as she and the chair hit the floor" (027).

Momentum is a result too. In 071 a man swinging a lasso is interrupted by a roar in the distance, and the prompt says that "because he's distracted, the lasso keeps spinning with its own momentum, but the rhythm wobbles and the circle grows". The man stops, the rope doesn't, and that detail gives the movement weight.

## Sustained force: write the struggle

Beyond a single impact there is sustained force: a tug of war, pushing a door, holding off a blade bearing down. In 096, Liu Hui grabs a rope and is dragged along by the convoy at its other end, and the prompt writes out the whole struggle:

> the rope snaps from slack to a taut straight diagonal … its tension drags Liu Hui's body towards the depth of the frame; his arms reach forward, both hands clench the rope and fight it; his body leans back against the tension, but he is still being pulled slowly forward; his feet don't stand firm, his heels drag two continuous braking furrows through the sand

The state of the rope, the body's posture, who is winning, and what's left on the ground: all four are there. Only then does it reach the face: "jaw clenched, his left eye narrowed in focused exertion". The expression comes last, as a result, not as an opening line like "he grits his teeth and strains".

## How many moves in one clip

Prompt 107 is the densest fight on the canvas: 15 seconds, 9 shots with hard cuts, about one and a half seconds a shot, each shot holding one moment of action. For example:

> [Shot 5 / low angle, strict side-on tracking / about 1.5 s] … the heavy sword comes down from the top right of the frame to the bottom left, and the moment it meets the curved sabre the opponent in the foreground raises to block, it freezes: a block, metal on metal. Sparks burst from the point of contact in a radial spray of real photographic grain. Under the weight of the blow the sabre bends, his body is pushed back by the impact, and his feet are driven back through the sand, leaving skid marks.

One contact point per shot. The contact has a direction (top right to bottom left), results (the blade bends, the man tips back, his feet slide), and sound.

But this prompt's status is failed. The export doesn't say why: it may have been moderation, or something else. The same heroine with the same weapon succeeded in prompt 106, with one storyboard image and a single line, "make a colour video from the storyboard". The canvas's other action scenes that worked are either one take (096) or 3 to 5 shots (087, 072). Our advice: one exchange per clip. Split a long fight into several clips and chain them with the last frame (see [Continuity](continuity.md)), or draw a storyboard first and let it carry the choreography (see [Storyboard](storyboard.md)).

## Moderation: write impact, not injury

Fight shots run into moderation easily. The canvas has a telling pair. Prompts 023, 024 and 025 are the same 1970s-wuxia scene-within-a-scene, all failed. Prompt 026 worked. Compared line by line, 026 mainly changed these:

| Failed versions | The version that worked |
|---|---|
| "raises the peach-wood sword in both hands and slashes diagonally at the woodcutter's chest; the moment the sword touches his chest" | "raises the peach-wood sword in both hands and swings it down towards the woodcutter" |
| "sword hits chest, 'thud'" | "a dull wooden knock, 'thud'" |
| "Chungking Express DNA", "Chungking Express" | "atmosphere", "Wong Kar-wai's modern Hong Kong look" |
| "talisman strips written in Taoist cinnabar" | "talisman strips written in cinnabar" |

They were changed together, so we can't tell which one did it. But it points the same way as the closing lines of prompt 107: "the opponents are knocked back, sent rolling or brought down by the blast, the impact and the force of the block; no injury detail at any point, no blood, no wounds, no description of damaged bodies".

What you can do:

- **Put the contact on the weapons, not the body**: blade on blade, sword on shield, a blow landing on a raised forearm.
- **Write the opponent's result as being knocked back, rolling, falling or passing out**, never the injured part or a wound.
- **When refused, remove words like film titles and religious terms first** (that's what 026 changed), then move the contact off the body and onto the weapons.
- What to do after a refusal: see [Why a Seedance video failed](https://haryai.com/en/docs/seedance-errors) and [Failures and moderation](failures-moderation.md). A refused task isn't charged, and on HaryAI the Unlock model of the same version has fewer content limits.

## Action without a fight

Much of the canvas's action has no fighting at all and runs on cause and effect. In 027 a friend bursts in, slaps the table and shouts, and Dan Mei "shudders hard at the noise; her head, tipped back, jerks back further by reflex; that backward jerk throws her upper body's balance towards the back of the chair; she and the chair tip over together, out of the frame". Each step causes the next, and the fall comes last. The prompt also says she is "not pushed", so the two bodies never touch (see [Several characters in one shot](multi-character.md)).

The comic action in 072 is another kind. The hero has dived head first into a storage chest, so only his kicking legs show, with the things he has thrown out scattered around it. The pose and the mess tell you what's going on. There's no need to show what he's doing inside the chest.

## Speed

In action shots the model readily adds slow motion by itself. Twenty-seven prompts on the canvas write "NOT slow motion" in their closing constraints, and four of them, 072 among them, add "real-time normal speed". When you want slow motion, say so: prompt 103 asks for "bullet time, a fisheye lens showing sparks from the greatsword's jet engine".

Speed is shown through the surroundings too. To make the nine-legged ship look like it's bolting, 072 writes "a fast rhythm of 3 to 4 steps a second, the hull bouncing slightly with the nine legs' stride, a heavy plume of sand kicked up under it … the sand under the hull must rise at least to the middle of the hull to read as a full gallop". "Fast" alone isn't enough. Write the traces that speed leaves.

## Check it

- Every move has a wind-up, an action, a contact and a result. The expression sits in the result.
- The contact is specific: which body part or weapon, touching what, at what moment.
- The force lands on the ground, props, cloth, dust, the camera and the sound.
- One exchange per clip. A long fight is split across clips, or storyboarded first.
- Contact is on the weapons. Opponents are knocked back or fall, with no wounds.
- Normal speed is written in. Slow motion only on the beat that needs it.

Template for breaking down moves: [`prompts/action-beats.en.txt`](../prompts/action-beats.en.txt) (Chinese: [`.zh.txt`](../prompts/action-beats.zh.txt)).
