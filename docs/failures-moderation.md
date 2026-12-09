# Failures and moderation: why a task fails and what to do

A video "fails" in three ways, and each needs a different fix:

1. **Refused on submit.** The request never becomes a task: the balance is too low, a resolution is wrong.
2. **The task fails.** It was queued and ends `failed` with an error. Content moderation, copyright and a reference file that can't be fetched all land here.
3. **It succeeds but can't be used.** The face drifts, an extra person appears, the action is wrong.

The first two cost nothing: a failed request isn't charged, and a failed task (a moderation refusal included) gets its hold refunded in full. The third one is what costs money, because it's billed as a success. So with the first two, diagnose quickly, change one thing and resubmit; the third is about the prompt and the references, covered in [Shot prompts](shot-prompts.md), [Character sheets](character-sheets.md) and [Continuity](continuity.md).

## Read the error before you change anything

When a Seedance task fails, HaryAI ends the error with a link to the matching section of the [Seedance errors page](https://haryai.com/en/docs/seedance-errors?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow). The order is:

1. Find which kind of error it is.
2. Change only what that kind points to.
3. Submit again.

Don't rewrite the whole prompt after a failure. Change ten things and even if it works you won't know which one did, and you'll hit it again. In the 万物生 canvas, 6 video nodes ended failed, and 5 of them are versions of the same film-studio scene (a Shaw Brothers-style martial arts film being shot on set). The export doesn't record why they failed, so we won't guess. All it shows is that the failed versions are no shorter and no less detailed than the ones that worked, so length wasn't necessarily the problem.

## Refused on submit

| Error | Why | What to do |
|---|---|---|
| `insufficient_user_quota` | The balance can't cover the hold | Set `duration`. Without it the hold is for the model's longest clip; with it, only the seconds you asked for |
| `model_not_found` | Your account can't use the model, or it's unavailable right now | `GET /v1/models` lists the models your key can use |
| `InvalidParameter` | A field is wrong | Most often the resolution: Flash, Fast and mini have no 1080p; or a length outside the model's range |
| `RateLimitExceeded` | The provider is busy for a moment | Wait a few seconds and resubmit |

## Why a task fails

### Copyright: `may be related to copyright restrictions`

Seedance judged the result to look like someone's protected work: a well-known character, film, brand or celebrity, or a song in the generated audio.

- Take those names out of the prompt and describe the looks and clothes in your own words.
- If the reference image is itself a well-known character, replace it.
- For audio, ask for a style of music instead of a named song, or generate without sound and add music in post with another tool (see [Post: sound and subtitles](post-sound-subtitles.md)).

Unlock refuses these too, so switching models won't help.

### Moderation: `may contain sensitive information`

The prompt, a reference or the result didn't pass the content check. Fights, wounds, horror and intimate scenes in a short drama are the likeliest to hit it.

In order:

1. **Switch to the same version's Unlock** (its name ends in Unlock, its id starts with `dreamina-`). It's the same model with fewer content limits, at a higher price. Being the same model, it usually cuts in with the scene's other shots without a jump.
2. If Unlock refuses too, tone the prompt down or replace the reference. The question then is what the viewer actually needs to see in this shot. Often it's the feeling and the outcome, not the details on the way: a fight can show the blow and the fall without a close-up of the wound; horror can work through sound and reactions rather than what's in the frame.

Don't start the whole series on Unlock. Shoot on the regular model and switch only the refused shots. Failures cost nothing, so only the shots that need Unlock pay its price.

HappyWan's errors are different codes for the same ideas: `DataInspectionFailed` is moderation, `IPInfringementSuspect` suspected infringement, `InvalidParameter` a bad field.

### A reference file couldn't be fetched: `could not be prepared`, `Failed to download`, `Timeout`

Seedance downloads every reference from its link. The link has to open for anyone without signing in, and keep working until the video is done. Links from chat apps and cloud drives, and links that expire, often fail.

- Upload the file, or send it as a base64 `data:` URL. HaryAI stores it and passes it upstream as a link.
- A damaged file or an unusual format fails too: save images again as JPEG or PNG and videos as MP4.
- Keep reference videos short and small.

### A reference image is the wrong size: `image pixel count`, `Aspect ratio must be between`

Each reference image needs 300 to 6000 px per side, at most 3.6 million pixels and an aspect ratio between 0.4 and 2.5. A JPEG about 2048 px on the long side always works.

In short-drama work the ratio is the usual trap: a turnaround laid out as a very long horizontal or vertical strip falls outside 0.4 to 2.5. The 9:16 four-panel and 16:9 layouts from [Character sheets](character-sheets.md) are within range. The other trap is pixels: scale 4K images down first.

### The ratio doesn't match the first frame: `the output ratio follows the first-frame image`

With a first frame (or a first and last frame), the video takes the first frame's shape. Set the ratio to `adaptive`, or crop the first frame to the ratio you want. For a vertical drama, make first frames at 9:16 from the start.

### Upstream briefly unavailable: `Upstream service temporarily unavailable`

Submit again.

### Anything else

If the error fits none of these, send it with the task id to HaryAI support.

## Real-person photos as references

Photos of real actors work as reference images. Seedance's official docs don't describe the path that makes this work (whitelisted channels and the asset library), but through HaryAI's channels we tested real photos as references on the regular Seedance models (not Unlock) in November 2026, and they generate normally. No Unlock needed.

If a task with a real photo fails, read the error first: it's most likely one of the kinds above (link, size, content), not the fact that the photo is of a real person.

Using someone's face needs their consent. That's a question of their likeness rights, separate from whether the model can generate it.

## It succeeded but can't be used

This one costs the most, and no error tells you why. The usual cases, and where to look:

| What you see | Most likely | See |
|---|---|---|
| The face or clothes differ from the last shot | The references aren't all there, or the prompt doesn't say what each one is for | [Character sheets](character-sheets.md) |
| An extra person, or the wrong number of people | The prompt doesn't say who is and isn't in the shot | [Several characters in a shot](multi-character.md) |
| Bodies warp, hands and feet twist | Too much action in one clip | [Action](action.md) |
| Lips don't match the line | The line is too long, or several people talk at once | [Dialogue and lip sync](dialogue-lipsync.md) |
| Text appears in the picture | A reference has text on it, or the prompt asks for text | [Character sheets](character-sheets.md) |
| Almost everything is right except one detail | | [Editing and extending video](video-editing.md) |

The method is the same as for the first two kinds: find the one thing that's wrong and change only that.
