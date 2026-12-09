# Character sheets: the same person in every shot

A video model imagines your character afresh in every shot. With words alone, the face, hair and clothes of shot two won't match shot one. Short-drama and comic-drama studios fix this before filming: every character, and every scene, vehicle and prop that recurs, gets one reference image (a character sheet, turnaround or model sheet; 人设图, 定妆图 or 三视图 in Chinese). Then every shot gets the sheets of whoever is in it, and the prompt says what each image is for.

This chapter covers how to make a sheet, which layout to use, how to cite it in a video prompt, and the mistakes we made along the way.

## The result first

On the left a plain full-body photo, on the right the sheet made from it (9:16, four panels).

| Photo | Character sheet |
|---|---|
| <img src="../examples/character-sheet/photo.webp" width="300"> | <img src="../examples/character-sheet/sheet-four-panel.webp" width="300"> |

The four panels:

- Top left: the face from the front, collarbones up.
- Top right: the same framing in pure profile.
- Bottom left: the body from the neck down, front view, with the face left out on purpose: proportions, outfit, props and shoes.
- Bottom right: the back, from the back of the head to the feet.

A plain light warm-grey backdrop, one rim light from behind on the right at 45 degrees, no fill. No text anywhere.

The prompt: [`prompts/character-sheet-person.en.txt`](../prompts/character-sheet-person.en.txt) (Chinese: [`.zh.txt`](../prompts/character-sheet-person.zh.txt)).

## Why this layout

There are several schools of character sheet. Each is built for whatever the image goes to next.

| Layout | What's on it | Built for |
|---|---|---|
| 9:16, four panels (this chapter) | face front, face profile, body without the face, back | models that take several reference images per shot, like Seedance 2.x, given the whole sheet |
| Three equal strips | front, side and back, full body, no text | tools that take one or two images, or want each angle cut out on its own |
| Close-up left, turnaround right | a big face on the left, front, side and back on the right | common in Chinese tutorials, used much like the strips |
| 21:9 labelled sheet | turnaround, a row of expressions, an action pose, the outfit laid out, a label under each | posting; the labels and the pose do little for a video model |

<img src="../examples/character-sheet/layout-three-strip.webp" width="600">

Three strips: each face is a tiny part of the image.

<img src="../examples/character-sheet/layout-labelled-21x9.webp" width="600">

The labelled 21:9 sheet looks great, but a video model may read the labels as something to draw.

Why four panels:

1. **More pixels for the face.** A video model recognises a person mostly by the face. In three strips each face is the size of a fingernail; here the front and the profile get a panel each.
2. **No text.** A video model treats words in a reference as part of the picture, so labels can turn up in the clip.
3. **A body panel without the face.** To change the face or the make-up, edit the top two panels; to change the outfit, edit the bottom left one. Neither touches the other.
4. **A hit was made this way.** 万物生 (Wan Wu Sheng), an AI comic drama with over 100 million views, uses this layout. Its whole canvas was exported to GitHub ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`): all 148 video nodes are Seedance 2.0 (111 of them with a prompt); each shot takes 0 to 9 images, characters, scenes, vehicles and a colour card together; and the sheets go in whole, never cut up.

## Making one

### From a photo

Pass the photo as the reference (Image 1) and use the prompt above. 2K is enough. A full-body photo in even light works best. A half-body photo works too: the model fills in the rest, so check the legs and the clothes it invents.

### From a description

Make one full-body image first (9:16, grey studio backdrop, standing naturally), settle that this is the person, then use it as Image 1 for the sheet. Don't go straight to four panels: if one panel is wrong, you redo all of them.

### Other subjects

| Subject | Layout | Prompt |
|---|---|---|
| Creature, vehicle, large prop | 16:9, 2×2 equal panels: side, front, top, three-quarter | [`sheet-creature-vehicle.en.txt`](../prompts/sheet-creature-vehicle.en.txt) |
| Product | front, back, side, top and the logo up close, on white | [`sheet-product.en.txt`](../prompts/sheet-product.en.txt) |
| Place | one wide image from the angle and in the light most shots use | written from the story |
| Colour card | 16:9 on white, 10 to 13 swatches in a row, hex codes under them | [`color-card.en.txt`](../prompts/color-card.en.txt) |

The colour card holds a whole series to one palette. Give it to every shot with "use only its colours".

## Check it

Compare the sheet with the reference, panel by panel:

- The same face, hair, outfit and proportions in every panel; the back matches the front (hair length, the back of the clothes).
- The profile is a true 90 degrees: only one eye shows.
- The right panels in the right places, nothing cut off, no extra fingers.
- No text the prompt didn't ask for.
- For a product: the logo and text right and in the same place on every view, and no part the real product doesn't have.

### Fix the panel that's wrong, only that one

Pass the sheet itself as the reference, name the panel and the change, and leave the rest alone. This is how the 万物生 canvas does it:

> Fine-tune the faces in the top-left, top-right and bottom-left panels: more menacing, a Central Asian look, no beard.

> Fine-tune the top-left and top-right panels: change the head-to-body ratio, a smaller head.

Start over only when most panels are wrong.

## Using it in a shot

1. Give the video model the sheet of everyone in the shot, plus the place and the colour card. Seedance 2.0, the model 万物生 used, takes up to nine reference images per shot; the limit differs by version, see the [model list](https://haryai.com/models.json).
2. At the top of the prompt, give each image one line saying what it's for:

```
Image 1 is Lin's visual anchor: her black shell jacket, black base layer, charcoal trousers and white trainers stay exactly as in this image. In this shot she is soaked by rain and running. She appears in shots 1 and 2 only.
Image 2 is the street's visual anchor: the wet asphalt and the neon signs stay as in this image.
Image 3 is the motorbike's visual anchor: its body shape and headlight stay as in this image. It appears in shot 2 only.
Image 4 is the colour card for the whole clip: use only its colours.
Shot 1: ...
```

([`video-anchor-lines.en.txt`](../prompts/video-anchor-lines.en.txt))

Each line says three things:

- **What must not change**: every piece of the outfit, a scar, a prosthetic, a logo. The more specific, the steadier.
- **What's different in this shot**: soaked, hurt, another pose. Leave it out and the model copies the clean, dry look of the sheet.
- **Which shots it's in**: in a multi-shot clip this keeps a character out of shots they don't belong in.

3. **Never use the sheet as the first frame.** The first frame is the clip's opening picture; a sheet there makes the clip start on a grid.
4. **Make every reference from the original sheet.** Don't take a frame from one shot as the character reference for the next: small drifts add up.

## Mistakes we made

- **Too many panels in a row and the labels slip.** Asked for seven close-ups in a row, the model drew four and put the labels under the wrong ones: "smile" under a profile. At most four a row, and no labels on sheets made for production.
- **Big expressions look fake.** Asked for a smile, it gave a wide toothy grin, and the skin and neck went AI-looking at once. Ask for small expressions: a closed-mouth smile, a frown.
- **The profile isn't 90 degrees.** "Side view" alone often turns the head most of the way. Add "only one eye visible".
- **The close-up isn't facing the camera.** It came out three-quarter. Fixing just that panel, as above, worked first time for us.
- **Shadows on the floor.** "No floor shadows" didn't remove them. Harmless as a reference, but a clip may pick up a shadow it shouldn't have; take them out in the panel fix.
- **Cutting the sheet up is unnecessary.** Some tools tell you to cut a sheet into single views before feeding them in. Seedance 2.x doesn't need it: it reads the whole sheet and finds the person.

## With an agent

The [HaryAI plugin](https://github.com/haryai-com/plugins) turns this chapter into steps an agent follows: pick the layout for the subject, make the sheet, check each panel, fix only the wrong one, and write the visual-anchor lines when filming. Once it's installed, tell your agent "make a character sheet of the lead from this photo, we'll film her with Seedance". The page: [haryai.com/en/ai-character-sheet](https://haryai.com/en/ai-character-sheet?utm_source=github&utm_medium=readme&utm_campaign=ai-short-drama-workflow).
