# Continuity: joining one shot to the next

A scene is several shots. When they don't join, the audience notices: someone jumps to another spot, wet clothes are suddenly dry, the light changes. This chapter covers the ways to join shots, and what each one holds and what it loses.

## First decide what the cut has to hold

There's no single way to join shots, because each way holds something different. Ask what the audience watches at this cut:

- **A seamless picture.** One action split in two, say a run cut midway. The next shot's first frame must be the last shot's final frame.
- **The same person.** A new angle or size, say a wide shot cutting to a close-up. The picture needn't continue, but the face, the clothes and the state (wet, hurt) must match.
- **The same space.** Where people stand, which way they face, where the light comes from.

Each way of joining holds part of this.

## Three ways to join

| Way | How | Holds | Tends to lose |
|---|---|---|---|
| Last frame as first frame | the previous clip's last frame opens the next | a seamless picture | the character: a first frame can't be combined with the character sheet, so a face that turns may change |
| Sheet plus words | give the next clip the character sheet again, and write the state and position | the same person | a continuous picture: only for cuts that change angle |
| Extend | a model that continues an existing clip (see [Editing and extending video](video-editing.md)) | direction and speed of the action | only some models do it; if the original came from another model, the look may change |

In the 万物生 canvas, 22 video prompts specify a first frame and 19 a last or final frame, for example "in the final frame the lieutenant keeps her arm stretched out". While writing one shot, it sets up the ending the next shot will start from.

## A test: joining on the last frame, and the face changed

We made Lin running in the rain with a Seedance 2.5 draft and asked the API to return the last frame too ([video](../examples/clips/lin-runs-draft-480p.mp4), last frame: [image](../examples/clips/lin-runs-draft-last-frame.webp)).

Then we gave that frame as the first frame to Seedance 2.0 mini: "She slows from a run to a stop in the rain, breathing hard, and looks back over her shoulder at the street behind her. The camera holds steady." ([video](../examples/clips/lin-continues-from-last-frame.mp4))

<img src="../examples/clips/lin-continues-from-last-frame-frames.webp" width="600">

The join is smooth: the first frame is the last clip's final frame, and the rain, neon, street and clothes all carry on. But in the second half, as she stops and turns, her face gets rounder and younger and stops looking like Lin.

The reason is simple: with a first frame you can't also give the character sheet, so the model only knows the face in that first frame, mid-run and not very clear. Once she turns, every other angle of her face is a guess.

What follows from it:

- **Joining on the last frame suits shots where the person doesn't turn much and the face isn't the point**: running, wide shots, an action carrying on.
- **When the face turns toward camera, or a close-up comes next, re-shoot with the character sheet** and cut on the action in the edit (see [Edit rhythm](edit-rhythm.md)) rather than forcing a continuous picture.
- **To have both**: make the seamless stretch from the last frame, cut it before the face drifts, and cut to a close-up made with the sheet.

## Getting the last frame

- Ask for it when you submit (on HaryAI the parameter is `return_last_frame`): the finished clip comes with its last frame as an image, the link good for 24 hours.
- Otherwise take it with ffmpeg: `ffmpeg -sseof -0.1 -i clip.mp4 -frames:v 1 last.png`.
- Use the clip's full resolution. If the clip will be upscaled, upscale first and take the frame after, so the next clip starts sharp.

## Habits that make joins steadier

- **End on a clean state.** While writing a shot, decide where it stops: standing still, the action finished, the face turned one way. The cleaner the ending, the easier the next start.
- **Restate the state in every prompt.** Wet, hurt, holding something: write it again in the next clip; the model doesn't remember.
- **Fix the light's direction.** Write "neon from the left of frame" in every clip so the light doesn't jump between shots.
- **Don't use a frame grab as the character reference.** Using the last clip's frame as the next clip's character reference lets errors pile up. Keep using the original sheet.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) saves the last frame next to the clip with `--last-frame`; the next clip starts from it with `--first`. For a change of angle it re-shoots with the character sheet instead.
