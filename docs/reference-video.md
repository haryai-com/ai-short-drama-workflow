# Reference video: shoot it like that clip

Some things are hard to put into words: the speed and path of a camera move, the rhythm of an action, the pitch of a performance. A reference video hands the model "like this" directly.

## What a reference video is for

A clip holds many things: people, a place, light, camera movement, action, rhythm. The model doesn't know which one you want, and if you don't say, it takes a bit of everything: the person starts to look like the person in the clip, and the place comes along too.

So the sentence that matters most is: take only this from the video, nothing else.

```
Video 1 is for the camera move only: the camera travels backward ahead of the runner at her pace, as in video 1; take nothing else from it, not its street, light or person.
```

Who the person is comes from the character sheet; where we are is in the prompt; the reference video covers only the thing it's named for.

## A test: our own clip as a camera reference

First we made Lin running toward the camera down a rainy street with a Seedance 2.5 draft, the camera travelling backward ahead of her ([video](../examples/clips/lin-runs-draft-480p.mp4)):

<img src="../examples/clips/lin-runs-draft-480p-frames.webp" width="600">

Then we gave that clip as the reference video, with Lin's character sheet, to Seedance 2.0 mini, and moved her to a subway platform ([video](../examples/clips/lin-platform-reference-video.mp4)):

<img src="../examples/clips/lin-platform-reference-video-frames.webp" width="600">

The camera move carried over: the camera travels backward ahead of her, with the same framing, the same place for her in the frame and the same running rhythm. The place became a platform with none of the rainy neon street left in it, and she is still Lin.

Two things worth noting:

1. **A clip you made can be the reference directly.** No download and upload: pass its video link. Use it as a reference within 24 hours of making it and HaryAI keeps a copy, so the link keeps working for 30 days. A camera move you got right becomes a move you can reuse.
2. **The reference has to show what you want.** Our first try used a stock clip we had at hand as the camera reference; the camera in it barely moved, so there was nothing to learn. Before picking a reference, ask: is the thing I want obvious in this clip?

## What you can reference

| You want | The reference needs | Say in the prompt |
|---|---|---|
| A camera move | a clear move (push, pull, follow, orbit, whip) | take only the move and its speed, not the people or place |
| An action | a clear full-body action | take only the action and rhythm; the person is image 1's character |
| A performance | expressions and body language | take only how it's played; face and clothes from the sheet |
| The same scene, continued | the previous shot | keep its place, light and positions |

33 of 万物生's 148 video nodes take a video as input: 31 upscale a clip already made, and 2 edit one (swapping the compass in the heroine's hand, removing a cord; see [Editing and extending video](video-editing.md)). No node on the canvas uses someone else's clip as a reference; every video input goes to working on its own clips.

## Cost

A reference video is billed by the second: its seconds count along with the output's. Trim a reference to the seconds you need before passing it. How many references a model takes, and how long, differs by version: see the [model list](https://haryai.com/models.json).

## Rights

Reference a technique (a camera move, an action), not someone else's people or pictures. Faces, characters and logos in another clip can leak into the result: say in the prompt not to take them, and skip material you're unsure about.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) passes a reference video with `--ref-video`, counts its seconds in the quote, and says in the prompt which one thing to take from it.
