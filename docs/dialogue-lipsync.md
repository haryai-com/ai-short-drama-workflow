# Dialogue and lip-sync

Short dramas move on their lines. This chapter is about getting a character to say the line right, with the mouth matching, and about when to let the model make the sound and when to record the line first and hand it in. For choosing the voice itself, see [Voices](voices.md).

## Two routes

**1. The model makes the sound.** Turn sound on and put the line in quotes: the model makes the picture, the line and the lip movement together. Easy, and fine for extras and test takes. The cost: the voice changes from shot to shot, and now and then a word changes.

**2. Record first, then hand it in.** Read the line with a voice tool, pass it as reference audio and write "audio 1 is her line and her voice": the model makes the picture and mouth to that recording. You decide both the voice and the words.

Leads, recurring characters and lines that must be word-perfect take the second route.

## A test: Lin says one English line

We first read one line with a voice tool ([`lin-line.wav`](../examples/clips/lin-line.wav), 3.9 seconds):

> You told me this city never sleeps. Tonight, neither do I.

Then we gave Lin's character sheet and that audio to Seedance 2.5 Flash (720p, 5 seconds, 9:16, sound on). The scene needs conflict and has to make sense: she has been followed all the way, can't shake him, and turns to face him; "You told me" says she knows him. An over-the-shoulder shot shows only the follower's blurred shoulder and the back of his head, so the audience knows who she's talking to without a second character sheet. The prompt:

```
Image 1 is the character sheet for Lin: keep her face, slick black low ponytail, black hooded zip jacket, black T-shirt, dark trousers and white sneakers exactly as in image 1. Audio 1 is her line and her voice. Night, heavy rain, a narrow street under a neon shop sign. Over-the-shoulder shot: in the foreground, out of focus, the shoulder and the back of the head of the man who has been following her, his face never seen. Lin, soaked from running, stands under the awning facing him, still catching her breath. She holds his gaze, takes one small step toward him and says the line in audio 1 in that voice, low and cold, with lip sync; her face stays controlled, only her jaw tightens. Rain streaks through the neon light, pink and blue reflections on her wet jacket. No subtitles, no text on the signs.
```

The result ([video](../examples/clips/lin-speaks-reference-audio.mp4)):

<img src="../examples/clips/lin-speaks-reference-audio-frames.webp" width="600">

Transcribed back, the clip's sound reads "You told me this city never sleeps. Tonight neither do I.", word for word the recording. Lin matches her sheet: she comes out of the rain, stops in front of him and says it low.

Two things didn't follow the prompt: she walks up from a distance instead of standing under the awning, and the neon sign still shows garbled letters despite "no text on the signs". Garbled signs are common: cover them in the edit, or ask for signs that are shapes only.

We first tried the same line on the cheapest Seedance, 2.0 mini, at 480p. The mouth matched too, but the picture was clearly worse, and she spoke to an empty camera, so nobody could tell whom she was talking to. A dialogue shot fails less on lip-sync than on the audience not knowing why the line is said.

## Judgement calls in a dialogue shot

- **How many words fit.** The shot has to hold the line plus its pauses and the reaction. Measure the line first (the recording's length is the measure), then set the shot's seconds. 万物生 prompt 093 asks for "the last syllable of the lieutenant's line, 'invitation', to finish before the last frame", so the cut never clips the line.
- **Say who is speaking.** With several people in frame, give each a line: name, voice and tone, then the words. Leave it vague and the wrong person may move their lips. See [Several characters in one shot](multi-character.md).
- **Mark offscreen voices.** If the speaker isn't in frame, write "offscreen, from the back of the frame". Otherwise the model makes someone on screen mouth it.
- **Give pace as a number.** "Fast" means different things; 万物生 writes "about 7 characters a second or more". In English, words per second.
- **Write emotion as something visible.** "Angry" works less well than "says it through clenched teeth, then looks away". In our experience, models act out actions more reliably than adjectives.
- **No subtitles.** Models burn the line into the picture, often misspelt. 36 of 万物生's 111 video prompts say "no subtitles". Add subtitles in the edit.

## When lip-sync goes wrong

- A long line, or several people talking over each other. Split it: one speaker, one stretch of dialogue per shot.
- The face is small or turned away. Mouths can't be read in wide shots or profile, and the model can't match them either. For a line that matters, frame a close-up.
- Mixed languages, numbers, names. Get them right in the recording first.
- The voice description fights the reference audio. See [Voices](voices.md).

## Re-syncing footage you already have

Native sound only syncs the mouth while the clip is made. To change a line in a finished shot, or dub it into another language (English for an overseas release, say), a lip-sync tool has to redo the picture. HaryAI doesn't sell one yet, so that step uses an outside tool. The alternative is to re-shoot the shot with the new recording as reference audio.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) passes the recording with `--ref-audio`, turns sound on with `--audio`, and says in the prompt whose line each clip is. The commands for the test above were written by a fresh agent following the plugin.
