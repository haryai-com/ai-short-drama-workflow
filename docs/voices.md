# Voices: one fixed voice per character

An audience knows a character by face and by voice. Character sheets fix the face; this chapter fixes the voice, so a character sounds like the same person in episode 1 and episode 20: the same timbre, pace and accent.

## The problem

When the video model makes the sound itself (sound on, the line in quotes), it picks a voice afresh for every shot. Writing "a gentle female voice" gets you ten different gentle voices in ten shots. As with faces, words can't hold a voice; a reference can.

So the approach mirrors character sheets: before filming, give every speaking character one reference audio clip, pass it to the model in every shot they speak in, and say in the prompt whose voice it is.

## How 万物生 does it

The 万物生 canvas has 23 uploaded audio nodes, used in two ways:

1. **A voice anchor.** One clip stands for one character's voice, cited like this (translated):

> [audio] is the voice anchor for the crab: in this section the crab's voice follows this anchor; a shrill, sharp-tongued Tianjin voice; first suspicious and probing, then begging for mercy at breakneck Tianjin speed, about 7 characters a second or more...

Besides the audio it writes three layers: the character's usual voice (shrill, Tianjin accent, sharp-tongued), the mood of this section (wary, then begging), and the speed (7+ characters a second). The audio says who; the words say how this section is spoken.

2. **Dialogue written speaker by speaker.** When several characters talk in turn, each gets a line with their voice described after the name:

> Lu Xia (voice [audio], Mandarin, a mild, slightly tired female voice, cool and detached, unhurried, a faint sigh, offscreen, from the back of the frame):
> Xiao Hua (voice [audio], Mandarin, bright and lively, smiling, medium volume, offscreen, from the back of the frame):

It even says where the voice comes from (the back of the frame, with or without an echo). That decides where the audience feels the speaker stands.

## Giving a character a voice

1. **Write a voice profile.** Apparent age, pitch, pace, accent, habits (drawn-out endings, fast talk, sighs). Keep it with the character's notes, like the look, shared by every shot.
2. **Make the reference with a voice tool.** One line that shows the character, a few seconds long. HaryAI doesn't sell text-to-speech or voice cloning yet, so this step uses an outside tool. Try several voices on the same line and compare.
3. **Pin it.** Note the voice name and settings with the character. Later lines use the same voice and settings; switching tools is recasting the role.
4. **Check the reading.** Transcribe the audio back to text and compare it with the script. Names, abbreviations and words with two readings go wrong most.

For a worked example, see [Dialogue and lip-sync](dialogue-lipsync.md): one English line for Lin, recorded first, then handed to the model to lip-sync.

## Two ways to use it: native sound and reference audio

| | Native sound | Reference audio |
|---|---|---|
| How | sound on, the line in quotes | pass a voice clip as reference audio |
| The voice | decided by the model, shot by shot | decided by the reference |
| The words | the model reads what's in the quotes | can be the clip itself, with the model lip-syncing to it |
| For | extras, one-off lines, test takes | leads, recurring characters, scenes that must match the final dub |

In practice the two stack: the reference holds the voice, the prompt sets this section's mood and pace.

How many audio references a model takes, and how long, differs by version: see the [model list](https://haryai.com/models.json). On the Seedance 2.0 family, reference audio needs an image or a video in the same request.

## Sound effects and ambience

万物生 writes sound effects into each time section as onomatopoeia:

> Section 1: Lu Xia's mild, detached line + fabric rustling, growing louder + armour plates clacking.

A named sound beats "some fabric noise": the model gets it right more often. Ambience (a dressing room, rain, a street) gets its own sentence, "background ... hum continues", so shots join without a jump in the room tone.

## When it goes wrong

- **The voice still drifts.** If the reference is short or noisy, use a cleaner, longer one. The other cause is a prompt description that fights the audio (a low voice in the clip, "bright" in the text): the model can't tell which to follow, so keep them consistent.
- **The words change.** With native sound the model sometimes alters a word. When the line must be exact, use reference audio or dub it afterwards.
- **Mixed languages.** Models easily misread English words and numbers inside Chinese lines, and the reverse. Get the reference reading right first, then pass it in.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) passes reference audio with a clip (`--ref-audio`) and says in the prompt whose voice it is. You make the reference itself with a voice tool first.
