# Cost: where a short drama's budget goes, and where to save

Almost all of an episode's cost is video. Writing the script and the storyboard with a chat model costs little; a character sheet or a storyboard frame costs about as much as one second of video or less, and a shot runs several seconds and is often generated more than once. So saving money is mostly about the video step: how many seconds each shot runs, at what resolution, and how many times it's generated.

This chapter has no prices; for the numbers see [the price table in the README](../README.md#what-it-costs). It's about how the money gets spent, and which steps can spend less.

## How video is billed

Seedance bills by "billing tokens":

```
billing tokens = (input video seconds + output seconds) × width × height × 24 / 1024
```

The formula tells you several things straight away:

- **Seconds and pixels set the token count.** 480p has fewer than half the pixels of 720p; 1080p has more than twice as many as 720p (and a higher rate per token).
- **Orientation doesn't change the price.** 9:16 and 16:9 have the same number of pixels.
- **Reference images are free.** Character sheets, places, colour cards, first and last frames add no tokens. Give the model what it needs.
- **Reference videos are not.** A reference video's seconds count as input. With a reference video the rate per token is lower, but there are more seconds to pay for.

HappyWan bills by the second, at the price of the output resolution, at any aspect ratio. A video you give it is billed by its seconds at the same price.

A failed request costs nothing, and a failed task is refunded in full. On submit an amount is held from your balance and settled to the real usage when the task ends. Always set `duration`: without it the hold is for the model's longest clip, and a low balance can get the request refused.

## The steps an episode pays for

A shot usually goes through these steps; three of them can be skipped:

1. **Write**: the script, the storyboard, a prompt per shot.
2. **Images**: character sheets (once per series) and each shot's first frame or storyboard frame.
3. **Cheap tries** (optional): one or two runs on a cheap model at 480p to check the action, the blocking and the timing.
4. **Draft** (optional, Seedance 2.5 only): a 480p draft from 2.5 itself, to see what the final will look like.
5. **Final**: the chosen model and resolution, generated once or a few times.
6. **Upscale** (optional): an outside tool takes 720p up to 1080p or more. HaryAI doesn't sell upscaling, so this step uses another tool.

The cheapest path skips steps 3 and 4 and makes each shot's final once. The most expensive path takes every step and adds retakes. One episode can mix the two: simple shots go straight to the final, hard ones get tried first.

## Straight to the final, or try first

What matters is whether the shot is settled.

- **A settled shot**: the character sheets are approved, the first frame is made and checked, the action is simple (sitting and talking, a turn of the head, a few steps). Make the final directly and save what the tries would cost.
- **An unsettled shot**: a new place seen for the first time, several people in frame, a fight, a complex camera move. Try it cheaply, and make the final once the action is right.

There's an even cheaper try: an image first. When a person's or a place's look isn't settled, make the first frame as an image, approve it, then use it for the video. An image costs far less than a clip, and testing a look with video is the most expensive way to do it.

## Cheap models and Draft mode show different things

| | A cheap model at 480p (2.0 mini, Fast, 2.5 Flash) | Seedance 2.5 Draft mode |
|---|---|---|
| Shows | action, blocking, timing, camera movement | how 2.5 itself renders texture, light and people |
| Doesn't show | the final model's look | only resolution and fine detail differ |
| Then | generate the final again on another model | turn the chosen draft straight into the 1080p final |

How Draft mode works: submit with `"draft": true` and you get a 480p draft, at the price of a 480p video. Once you pick one, submit again with only that draft's task id in `content`, and you get the 1080p final. It keeps the draft's prompt, references, length and ratio, so don't send them again. A draft can be turned into a final for 14 days. The final has the draft's content, but isn't guaranteed to match it frame for frame. Only Seedance 2.5 and its Unlock have Draft mode; Flash doesn't.

We tried one with Lin: a Seedance 2.5 draft, 480p, 5 seconds, running toward the camera down a rainy street ([video](../examples/clips/lin-runs-draft-480p.mp4)).

<img src="../examples/clips/lin-runs-draft-480p-frames.webp" width="600">

The draft already shows the final's light, camera and character; this one clip is enough to decide whether it's worth 1080p. We didn't turn it into a final. We used it twice instead: its last frame started the next shot (see [Continuity](continuity.md)), and its camera move became the reference for another scene (see [Reference video](reference-video.md)). A draft is footage, not just a preview.

Draft mode doesn't make the final cheaper. It makes the takes you reject cheaper. It's worth it when a shot may take several tries; for a shot that will land first time, going straight to the final costs less.

## Where money is wasted

**Generating more than you use.** You pay by the second, so a shot that uses 3 seconds in the edit and was generated at 15 wastes four fifths. In the 万物生 canvas, 50 of the 111 video nodes run 15 seconds, Seedance 2.0's longest. But most of those prompts write out a whole stretch of a scene: several timed beats of action, cuts inside the clip, or one continuous take following a character (see `video-prompts.md` in the [万物生 canvas export](https://github.com/Phantomlau3674/ai-film-director-workbench)). A long clip isn't waste; generating seconds you don't use is.

**Rerolling the same prompt.** Submitting again without changing what was wrong is paying to gamble. In the 万物生 canvas, 13 prompts were generated twice, word for word. Before each retake, work out what went wrong and change only that.

**Remaking a whole clip for a small mistake.** The performance and the camera are right, only the prop in a hand is wrong or a cord hangs where it shouldn't. A retake may well lose what was right. Consider [editing the clip](video-editing.md) first.

**1080p for every shot.** Viewers watch on phones, and 720p is enough for most shots. 46 of 万物生's shots were generated at 720p, and some of them were upscaled afterwards. Use 1080p only where a platform asks for it or the shot goes into a big-screen cut.

**Redoing a long shot from the start.** When the last two seconds of a 15-second shot are wrong, keep the part that's right and continue from where it breaks instead (next section).

## Continuing: the last frame as the next first frame

Add `"return_last_frame": true` when you submit a Seedance task, and a successful result also carries the clip's last frame as an image, `content.last_frame_url`. Use it as the next clip's `first_frame` and the next clip starts where this one ended. The image link expires after 24 hours, so download or use it before then.

This saves money twice: a long shot can be made as a few short clips joined together, and only the wrong one is redone; and when the edit needs a few more seconds, nothing has to be generated again from the start. How to make the action and the sound join cleanly: see [Continuity](continuity.md).

To use a generated video as a reference for the next clip, pass its `content.video_url` as it is; no download and upload. The first use as a reference has to be within 24 hours of generating it, and from then on the link works for 30 days.

## Set the budget and the stop line before you shoot

Before an episode, write down:

1. How many shots, how many seconds each, and which model and resolution each one uses.
2. Which shots are key and may get several tries; every other shot passes on the first take that works.
3. The most tries any shot gets. When it's still wrong at that point, stop rerolling and change the approach: split the shot, simplify the action, change the references, or move up a model.

Point 3 is the one people skip, and the one that costs most. When a shot is stuck, "one more try" feels cheap, and a dozen tries later that one shot may have cost more than half the episode.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) quotes before every video and weighs the options this chapter describes (straight to the final, an image first, Draft mode, a cheap model first) with what each costs, and generates only after you confirm.
