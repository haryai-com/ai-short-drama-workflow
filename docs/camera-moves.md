# Camera moves: what each one is for

Leave the camera out of the prompt and the model may add a little push-in or a little orbit. Write "push in" and it may push all the way to the face. The many "no push-in" and "no orbit" rules on the canvas are written against exactly this. So a camera move needs two things written: how the camera moves and why, and how it must not move.

This chapter turns the moves actually used on the 万物生 canvas (exported in [ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench)) into a vocabulary, each with the canvas's wording and what it was for.

## First decide: move or don't

On the canvas, about 30 prompts write a fixed camera (locked-off, tripod, static). Comedy and dialogue use it most: prompts 027 and 028 both say "tripod completely fixed, no camera movement, no frame skipping". The reasons are practical:

- The audience is watching the acting. Move the camera and you split their attention.
- A fixed shot is the easiest to cut and the easiest to continue.
- The model has one thing fewer to handle, so people and action should hold better (this one is our reasoning).

Many "fixed" shots still breathe a little. Prompt 001 says "a fixed shot with a very slight handheld breath (not a camera move, just the small natural sway of a handheld)". The part in brackets matters: it tells the model the sway is texture, not a move.

There are only a few reasons to move: to stay with someone who is moving, to reveal something outside the frame, to change the distance between the audience and a character (emotion), or to get from one place to another. If you can't say which, don't move.

## The vocabulary

The counts below are a rough keyword count of how many of the 98 distinct prompts mention each move. Some of the mentions forbid it.

| Move | What it's for | On the canvas |
|---|---|---|
| Locked off (about 30) | let the acting and action speak | 027, 028: tripod completely fixed, no movement |
| Handheld (34) | presence, tension, documentary feel | 001: fixed plus a handheld breath; 111: behind-the-scenes on a phone, "the picture keeps shaking slightly with the hand" |
| Push-in (thirty-odd, some forbidding it) | narrow attention to one point, build pressure | 056: a slow handheld push from the whole compass to its needle; 087: a two-shot of two dazed men with a very slow push-in throughout |
| Pull-back (8) | reveal: the detail first, then the whole | 058: straight down from above, a steady pull from the master's face to the wide shot of three attendants around him |
| Pan (12) | the camera stays put and turns to look | 012: tripod fixed, a horizontal pan following the heroine as she runs; 041: the camera tilts down to watch her take a compass out of her bag |
| Tracking (34) | stay with someone moving | 045: a Steadicam about 2 m in front of her, backing away at a steady pace, at chest height; 035: a handheld 12mm following her down a narrow corridor |
| Orbit (17, one forbidding it) | show a change in a person, or turn the background into view | 096: from front three-quarter, past the side, over the shoulder from behind, back to front three-quarter; 110: an arc that pushes in at the same time and stops on a side close-up |
| Overhead, aerial (13) and rising | lay out the space, or build up to a burst | 072: an aerial from the stratosphere shows the whole chase; 087: a very slow rise and push-in while he gathers himself, stopping dead at the moment he leaps |
| Whip pan (6) | transitions, a comic sudden stop | 093: a whip of about half a second between shots 2 and 3, landing on two frozen mechanical creatures |
| Jolt (4) | the camera is shaken by an impact | 087: "a single heavy seismic camera jolt", then no more movement |

A few of them in more detail.

### Tracking: say which side, how far and how high

Prompt 045 is a typical tracking shot:

> the camera straight in front of Dan Mei, level, Steadicam, backing away at a steady pace, about 2 m from her, at her chest height, framing her from the waist up, front on … she stays in the centre of the frame

Side, distance, height, framing and where she sits in the frame: all five are there. Leave one out and the model fills it in, often with a push-in or an orbit you didn't want.

A lateral track also needs movement in depth forbidden. Prompts 018 to 022 say "strictly lateral side tracking, perfectly parallel … all movement strictly horizontal, never towards her, never away, no Z-axis movement".

### Push-in and pull-back: give the start and end framing

"Push in" has no end of its own. Prompt 056 says "from the whole compass to a close-up of the needle in its centre", a start and an end, both framings. Prompt 058 writes its pull-back in three stages, saying who enters the frame at each stage and what they are doing.

The push-in is also the move the canvas forbids most. Nine prompts (010, 012, 013, 014, 016 and 018 to 022) say something like "never push in to the chest up or a close-up of the face". These are costume-change and full-body blocking shots, where the clothes and feet must stay in frame. With that many bans, the model evidently drifts in towards people, so when you need the whole body, say no push-in.

### Orbit: give it a reason and a landing

The orbit in prompt 096 follows the character's state. From the front we see him burst out of the sand, from behind over his shoulder we see him catch up with the convoy ahead, and from the front again we see him grab the rope and get dragged along. Each part of the circle matches a part of the story. Prompt 110 gives the landing: "the camera finally lands on Dan Mei in a side medium close-up … holds half a second and ends".

When the camera should spin in place, guard against an orbit. Prompt 060 wants one full turn of the deck to use as stills. It says "the camera only rotates on its own vertical axis", "like a security camera spinning on its mount", and adds a separate rule: "never orbit". Spinning in place and circling around are close in words, which is why the separate ban is there.

### Whip pan: a motive and a landing

A whip pan works best with a motive. In prompt 108 it follows a head turn: "his head turns quickly to frame right, the camera whips right with it, and where the whip ends it lands on Dan Mei lying on the deck". The person turns first and the camera follows, so the audience feels it is looking where he looked.

Prompt 093 uses the whip as a comic beat. Liu Hui bellows "Take it apart!", the camera whips for about half a second, and lands on the two creatures he shouted at, "completely still, frozen", followed by "sudden dead silence". Fast movement into total stillness and total quiet: the joke is in the contrast.

### The camera gets shaken

In an action scene, a camera that reacts to the impact does more than an ever bigger impact. The canvas writes it as once, short, and then still: "a single heavy seismic camera jolt, then the camera stays where it stopped and moves no further". Prompt 087 also lets the handheld shake follow the story: when a woman coughs, "the handheld shake suddenly grows to a heavy handheld jolt", and when the cough passes it "goes back to a light breathing shake".

## Say which "one take" you mean

About 30 prompts on the canvas say "one take" or "single take", but not all mean the same thing. Prompt 003 says "a 7-second one-take with 3 hard cuts", and prompt 001's one-take also ends on a hard cut to black. Make it exact for the model. A one-take is one camera running without a break and no cuts. If there are cuts, write "several shots with hard cuts" and describe each shot.

## Wipes: hide the cut inside the picture

The cleverest camera trick on the canvas is to have something pass in front of the lens and make the change while the frame is covered:

- Prompts 007 to 014: a passer-by "crosses fast through the right foreground, covering Dan Mei completely for half a second; when he has passed, she is already in outfit 2".
- Prompt 012: an old newspaper blows in front of the lens and covers the frame for half a second. When it blows away she is in her third outfit.
- Prompts 018 to 022: as the camera tracks sideways, the edge of a monitor sweeps in from the right and covers her, and the picture becomes the 1970s film set inside the monitor.
- Prompt 035: she walks through a black blackout curtain, "the curtain covers the lens completely, the picture goes quickly to full black, black held for about half a second".

This also works across clips. Prompt 061 ends with a "mask join": a mechanical horse walks into the foreground against the light and becomes a pure black silhouette filling the frame, "leaving a seamless join for the next clip". Prompt 062 opens with exactly that: "a black palace pillar completely blocks the lens", then the pillar slides out of frame. Two clips made separately join like one shot. A whip pan can join clips the same way. In its last second prompt 026 whips the picture into horizontal streaks of blur, and prompt 027 takes a frame of horizontal blur as its first frame and resolves out of it. (The canvas gives that image in as a reference alongside the character sheets and calls it the first frame in the prompt; on HaryAI's API a first frame and reference images can't go in one task, see [Storyboard](storyboard.md).) For the editing side, see [Edit rhythm](edit-rhythm.md) and [Continuity](continuity.md).

## Lens: write one while you're there

Most shots on the canvas name a focal length. It is shorthand for the framing, the perspective and the depth of field all at once:

- 12mm wide plus handheld (prompt 035): the clutter on both sides of the corridor crowds the edges of the frame, "a cramped, claustrophobic feel".
- 50mm (prompt 060): "the most natural, eye-like view", with no barrel distortion, no fisheye, straight lines kept straight.
- 85mm with shallow depth of field (prompt 093): a close-up, the background melted into colour.

Don't take the number too literally. Its use is to say in one go whether the shot is wide, normal or long.

## Checklist for one camera move

- A reason: following someone, revealing, changing distance, or a transition. You can say which.
- Start and end: what's in frame at the start, what framing it ends on.
- Path and speed: which way round, steady or stopping dead, how fast.
- Where the camera is relative to the person: which side, how far, how high.
- What it must not do: no push-in, no orbit, no movement in depth, no slow motion. Twenty-five prompts on the canvas say "NOT slow motion", which suggests the model slowing action down on its own was a problem the makers kept running into.
- For a move words can't pin down, give a reference video and say to copy only its camera move, not the people in it (see [Reference video](reference-video.md)).

Ready lines: [`prompts/camera-moves-lines.en.txt`](../prompts/camera-moves-lines.en.txt) (Chinese: [`.zh.txt`](../prompts/camera-moves-lines.zh.txt)).
