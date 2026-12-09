# Editing and extending video: change one thing in a shot, or carry it on

A clip is almost right, except for one thing: the lead holds the wrong prop, a cord hangs off her clothes, a sign has appeared in the background. A retake may well lose what was right: the expression, the camera move, the timing. Or the shot is fine but too short, or its last two seconds need to go another way.

This chapter covers two things: how to change a clip you already have, and how to continue from it; and when to edit rather than reshoot.

## Edit or reshoot

Start with what's wrong:

| What's wrong | What to do |
|---|---|
| A prop, a small detail on the clothes, a colour, an object that shouldn't be in the background | Edit |
| The performance, the action, the blocking, the camera move | Reshoot |
| The start is right, the last few seconds aren't | Cut the wrong part and continue from where it breaks |
| The shot is too short | Extend |
| The face differs from the character sheet all the way through | Reshoot, and check the references first (see [Character sheets](character-sheets.md)) |

The reasoning: an edit keeps the original and changes one part, so it suits "something in the picture" being wrong. The action and the camera are the clip's skeleton; when the skeleton is wrong, no edit saves it.

Then the money. An edit pays for the video you give it: HappyWan bills input seconds plus output seconds, so editing a 10-second clip bills about 20 seconds; Seedance with a reference video has a lower rate per token but counts the input seconds too. A reshoot pays only for its output, but may not land first time. So the question is: would a reshoot get the right part again? If the action is simple and any take would look about the same, reshoot. If that expression or that camera move happened by luck, edit.

## Editing with HappyWan

HappyWan has an edit mode. Pass the original as a reference video, set `reference_task_type` to `edit`, and say in the prompt what to change:

```json
{
  "model": "happywan",
  "input": {
    "prompt": "Replace the compass in the lead's hand in Video 1 with the brass bell from Image 1. Change nothing else.",
    "media": [
      {"type": "reference_video", "url": "https://…/shot-12.mp4"},
      {"type": "reference_image", "url": "https://…/bell.jpg"}
    ]
  },
  "parameters": {"resolution": "720P", "reference_task_type": "edit"}
}
```

- The output is as long as the original: leave `duration` out, or set it to -1.
- Media are numbered per type in the prompt: the first reference video is Video 1, the first reference image Image 1.
- `reference_task_type` defaults to `auto`, where the model works out from the prompt whether you want an edit, an extension or just a reference. Set `edit` explicitly so it doesn't guess wrong.
- Billing: the original's seconds plus the output's, at the output resolution's price. A failure is refunded in full.

The API details are in [HaryAI's video API docs](https://haryai.com/docs/video.md).

## Editing with Seedance

Seedance has no separate edit mode in HaryAI's API. Pass the original as a reference video (`reference_video`) and say in the prompt what to change and that the rest stays. That's how 万物生 edited clips on Seedance 2.0; the canvas has two examples:

> In the video, replace the compass in the heroine's hand with (an image of the new compass). Change nothing else.

> Remove the red cord connecting the compass in the white-clad heroine's hand to her neck. Make no other change.

Note that these are two nodes: one change at a time.

If the clip was generated on HaryAI, put its `content.video_url` straight into the reference video; no download and upload. The first use as a reference has to be within 24 hours of generating it, and from then on the link works for 30 days. Reference videos have a length limit, longer on 2.5 and 2.5 Flash than on the 2.0 models; see the [video API docs](https://haryai.com/docs/video.md). Set `duration` to the original's length.

Which to use: if the shot was made on Seedance, edit it on Seedance so the look doesn't change. If the original is longer than Seedance takes as a reference video, or you want an explicit edit mode, use HappyWan.

## Writing an edit prompt

- **Name what changes and what it becomes.** "The compass in the heroine's hand" beats "the prop". Show the new thing with a reference image; it holds better than a description.
- **Add "change nothing else".** It tells the model where this edit ends.
- **One change at a time.** Two things to fix means two edits. Fix two at once and if it goes wrong you won't know which caused it.
- **Write only the change, not the whole scene again.** The model already has the clip; describe the scene again and it may take that as something to change.

Template: [`prompts/video-editing-local.en.txt`](../prompts/video-editing-local.en.txt) (Chinese: [`.zh.txt`](../prompts/video-editing-local.zh.txt)).

## Trim first

You pay for input seconds, and reference videos have a length limit. If the edit uses only the middle 6 seconds of a 15-second shot, cut those 6 seconds out before sending them. A Seedance reference video has to be at least 2 seconds.

## Check the edit

Put the edited clip next to the original:

- The change was made, and the new thing matches its reference image.
- Nothing else moved: the face, the clothes, the background, the light, the camera.
- The sound and the lips. HappyWan generates sound by default, and its docs don't say whether edit mode keeps the original sound, so listen every time; if it doesn't match, put the original's sound back in post.
- The length matches the original, so it drops straight into the cut.

If an edit goes wrong, go back to the original and edit again; don't edit the edited version. As with character sheets, each pass can add a little drift, and a chain of edits drifts further each time.

## Continuing a shot

### Seedance: the last frame as the first frame

Add `"return_last_frame": true` when you submit, and the result also carries the clip's last frame as an image, `content.last_frame_url`. Use it as the next clip's `first_frame` and it starts there. The image expires after 24 hours.

Keep in mind that the last frame is only a picture. The next clip learns from it where the characters are, their pose and the light, but not how fast the action was moving, in which direction, or what it sounded like. So this join works best where the action stops or slows down. Also, one task takes either first and last frames or reference images, not both: with a first frame you can't pass the character sheets, and the character rests on that one frame. Chain clip after clip and the face slowly drifts; after a few, cut to a new shot that goes back to the sheets.

The same works for a shot whose start is right and whose end isn't: find the last good frame in your editor, export it, and use it as the first frame to reshoot the second half.

### HappyWan: extend

Pass the original as a reference video, set `reference_task_type` to `extend`, and write what happens next.

- Extending forward, the output is only the new segment, and `duration` is its length; join it after the original in the edit.
- It can also extend backward, or both ways at once. Both ways at once, the output is the whole clip, and `duration` is the extensions plus the original.
- Extend gets the whole original, not one picture, so the direction and speed of the action are easier to carry on. Reference images can go in too, so the character doesn't rest on the last clip alone.
- Billing is again the original's seconds plus the output's. Keep only the end of the original that matters for the extension and you pay less for input.

Template: [`prompts/video-editing-extend.en.txt`](../prompts/video-editing-extend.en.txt) (Chinese: [`.zh.txt`](../prompts/video-editing-extend.zh.txt)).

How to make action and sound join cleanly across shots: see [Continuity](continuity.md).

## What needs an outside tool

HaryAI doesn't sell these, so they use other tools: lip-syncing existing footage to new audio, upscaling (see [Upscale and delivery](upscale-delivery.md)), frame interpolation and matting.
