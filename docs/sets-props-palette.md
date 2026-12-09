# Sets, props and the colour card: the same world in every shot

[Character sheets](character-sheets.md) hold the people. But in every shot the video model imagines everything around them afresh too: the window moves to another wall, the ship's nine legs become six, the same sunset is orange in one segment and pink in the next. Viewers watch faces hardest and the setting less, but once they notice "this isn't the place we were just in", it breaks the spell as much as a new face does.

This chapter covers when places, props and vehicles need a reference image and how to make one, how to handle day, night and other states of the same place, and what the colour card actually does in the pipeline. Chapter 1 gave these a single table; this chapter goes into the judgment behind it.

## When a place needs a reference image

Not every place needs one. Three things decide it:

| Situation | What to do |
|---|---|
| It appears in one segment only, as a single take | Words are enough; one generation is consistent with itself |
| It appears in two or more segments | Make a reference image and give it to every segment |
| Who stands where, which way a door faces or where people come in matters to the story | Besides the reference image, make a top-down floor plan |

The reason is the segment from [the previous chapter](script-to-episodes.md). Inside one generation, what a place looks like is worked out once. Across two generations, only a reference image pulls it back to the same look.

The 万物生 canvas ([ai-film-director-workbench](https://github.com/Phantomlau3674/ai-film-director-workbench), `sources/neowow-wanwusheng`) handles its places in different ways:

- **The ship's deck.** Nearly every segment of episode 1 happens on this ship, so one deck image runs through all of them, and each segment's prompt has a line making it the deck's visual anchor.
- **A bedroom.** A morning scene uses three images: the bedroom dark with the curtains shut, the same bedroom with morning light pouring in, and the bathroom. Each light state of the room gets its own image, and the prompt names which one applies at which moment.
- **A dressing room.** A single-take blocking scene gets a top-down plan, and the prompt calls it the reference for "化妆间的演员站位和路线" (where the actors stand and walk in the dressing room): the make-up table on the left, the costume rack at the back, the door at the back right, who stands where, where the lead enters and which door she heads for.
- **A plan of the deck.** The canvas took four frames of the deck from one video it had already made, at different moments, and generated a top-down "god's-eye view" from them. A plan worked out from footage already shot keeps later shots in line with earlier ones.

### Making a place reference

- **No people.** People in a place reference can end up in the clip. One edit prompt on the canvas is just "去掉画面里的人。其他不变。" (remove the people, change nothing else): it turned a frame from a clip into an empty set, which then became the opening picture of the dressing-room segment. The canvas gives it in as a reference, together with the character sheets, and the prompt calls it the first frame; on HaryAI's API a first frame and reference images can't go in one task, and [storyboard](storyboard.md) covers how to choose between them.
- **The story's light.** The light in the place image is the light of that place in the drama. If it's wrong, every later prompt has to fight it.
- **The angle most shots use.** One wide picture, looking the way this place is most often filmed.

Prompt: [`prompts/sets-props-palette-place.en.txt`](../prompts/sets-props-palette-place.en.txt). Floor plan: [`prompts/sets-props-palette-map.en.txt`](../prompts/sets-props-palette-map.en.txt).

## Day, night and other states

To a video model, the same place in different light is almost a different place: the colours, the shadows, what's bright and what's dark all change. Write "at night" in the prompt and the model paints its own idea of night, which may not be the room in your daytime image.

So a light variant gets its own image, edited from the original rather than generated again from words. Give it the daytime image and write "the same room, the same furniture and layout, now late at night with only a desk lamp on, change nothing else". The walls, windows and furniture stay where they were and only the light changes. Prompt: [`prompts/sets-props-palette-variant.en.txt`](../prompts/sets-props-palette-variant.en.txt).

Not every change of state is worth a new image. Late in episode 1 of 万物生 the ship is dragged down and its bow ploughs into the sand. The canvas made no new deck image for the fallen ship. It wrote the state into the anchor line and framed around it:

> 本段船处于倒地姿态但取景仅展示局部水平甲板不展示船体倾斜。

(In this segment the ship has fallen, but frame only a level patch of deck and don't show the hull tilting.) Another segment simply says "甲板视觉假设为水平状态" (treat the deck as level). The test: if the changed state will be seen whole and more than once, make a new image. If it's glimpsed, or you can frame around it, write it in the anchor line and pick a camera position that hides it.

## Props and vehicles

A prop needs its own reference image when:

- someone holds or uses it, and it will be in close-ups;
- it moves the story and viewers have to recognise it;
- it has parts that drift: a count (how many legs, how many guns), a logo, an inscription, an unusual structure.

Something seen once in the background needs only words.

The one-man sand skiff in 万物生 uses the 16:9 four-panel layout from chapter 1 (side, front, top, three-quarter), and its prompt does two things worth copying:

1. **The same backdrop and light as its faction's character sheets.** The prompt says "Same studio environment as the Sand Hunter character sheets—reads as part of the same photoshoot session". People, creatures and boats shot in the same studio under the same light look like they belong to one world when they meet in a clip.
2. **Before generating, write down what it will most likely turn into.** The prompt ends with practical notes. The first names the biggest risk: the one-man craft tends to come out as a multi-crew warship, so it must be a 2.5-metre single-pilot boat. Then there's a corrective line ready for each way it can go wrong: a wheeled car, a water boat, steampunk. When you design something, work out which common object the model will drift towards, and check that first.

Two more cases:

- **Props whose details get close-ups**, such as weapons. The canvas made a design sheet with detail panels: besides the full front and side, one close-up of the vents and one of the grip. Whatever a close-up must show clearly needs its own large view on the sheet.
- **Props with states**, such as the ship's wheel: an ordinary bronze wheel, then a mechanical one once the crab wraps itself around it. Every prompt says which state this segment shows: "萌螃蟹剥离后船舵恢复为此普通青铜船舵静态状态" (once the crab peels off, the wheel goes back to this plain, still bronze wheel). Ideally each state has its own image; at the least, the anchor line says which one is current.

### Write counts every time

The hero's ship in 万物生 has nine mechanical legs. Nearly every prompt with the ship in it says "9条机械腿" (nine mechanical legs) again, along with constraints like "not in step" and "never slow". Counts drift easily: being countable in the reference doesn't make them countable in the clip. For anything recognised by a number, put the number in every segment's anchor line.

## The colour card: what it actually does

A colour card looks like a row of swatches. In the pipeline it does two jobs:

1. **It keeps colour within bounds.** Each segment is a separate generation and each drifts a little in colour. Giving every segment the same card puts a limit on the drift.
2. **It names the colours.** Each swatch carries its hex code, so a prompt can call for it by name. Of the 111 video prompts on the 万物生 canvas, 44 write hex codes straight into the text, like "#C8581F落日橙天空" (a #C8581F sunset-orange sky) or "#4FC3D9青色电弧机械眼" (a #4FC3D9 cyan-arc mechanical eye). Say "an orange sky" and the model picks its own orange; give the code and it has a definite target.

### How the canvas makes its cards

The canvas has 9 colour cards, mostly one per segment, 13 swatches each. The prompts for the segment cards spell out the design:

> 【色板设计】13色复合色板=6色跨段共享(承段1视觉一致性)+7色段2新增前景色

(Palette design: 13 colours = 6 shared across segments, carried from segment 1 for consistency, + 7 new foreground colours for segment 2.) Segment 2 shares 6 colours with segment 1, segment 3 shares 7, segment 5 shares 8. The shared ones (pitch black, mecha bronze-olive, ancient dark gold, cyan arc, sunset gold, dusk orange) tie the segments into one drama. The new ones cover whoever and whatever is new in the segment: for segment 2, the hero's wine-red robe, cream shirt, leather and prosthetic grey, and the blue of the crab's eyes.

Every swatch says what it paints: "落日橙#C8581F（背景天空，承段1）" (dusk orange, the background sky, carried from segment 1), "青色电弧#4FC3D9（江流眼睛+萌螃蟹关节缝隙，承段1）" (cyan arc, Jiang Liu's eyes and the crab's joint seams). In the later segments the cards start to carry the colours of light: golden direct light #F0B670, cool blue shadow #4A5870. The video prompts follow: "#F0B670金色直射光打在面光面上+#4A5870冷蓝阴影补色覆盖背光面" (#F0B670 golden direct light on the lit faces, #4A5870 cool blue shadow filling the shaded side). By then the card holds not only the colours of things but the light of the segment.

### What follows from this

- **More than one card per drama.** Thirteen swatches can't hold every costume in a series. Make one card per segment with only the colours that segment's picture will show. Our guess is that a colour on the card with no place in the picture invites the model to find a use for it, so leave out colours that don't belong.
- **One list of shared colours.** Copy the shared hex codes from one place; don't rename or re-pick them for every card. #C8581F today and #C85A20 tomorrow look the same to the eye, and over dozens of segments they become two different skies.
- **Separate cards for day and night.** Since the card holds the light too, a night scene needs a night card with night light and shadow colours, rather than the day card plus "at night" in the prompt.
- **Say what each colour is for.** A hex code with no job doesn't tell the model which is the sky and which is the coat.

Segment card prompt: [`prompts/sets-props-palette-segment-card.en.txt`](../prompts/sets-props-palette-segment-card.en.txt). The general card from chapter 1: [`prompts/color-card.en.txt`](../prompts/color-card.en.txt).

## Lining them up for one clip

Each clip takes a limited number of reference images: up to 9 on Seedance 2.0, which 万物生 used, and a different number on other versions (see the [model list](https://haryai.com/models.json)). Segment 5, the lieutenant's entrance, gets six: the hero's sheet, the deck, the lieutenant's sheet, the sand skiff, the colour card and the storyboard.

When there are more images than slots, rank them by how much of the frame each subject takes and whether it will be seen clearly. Character sheets first, then the place, then props and vehicles that come close to the camera; the colour card is in nearly every segment. Something small and far off in the frame can go without an image, described in words and hex codes.

One more case: using a frame from the previous clip as this segment's place reference. It's the closest match for the set and the composition, but the people in it have already drifted a little. The canvas splits the jobs:

> 作为前段镜头江流刚开炮完场景+炮筒+甲板+背景天空与桅杆的视觉与构图参考+仅作场景与构图参考非首帧严格复刻+江流外观以人设图为准。

(The previous shot, just after Jiang Liu fires the cannon, as the visual and composition reference for the cannon, the deck, the sky and the mast; for the set and composition only, not a first frame to copy exactly; Jiang Liu's look follows his character sheet.) The frame holds the set and the composition; how the person looks still comes from the sheet. It's the same reason as chapter 1's rule to make every reference from the original sheet.

## With an agent

The character-sheet steps in the [HaryAI plugin](https://github.com/haryai-com/plugins) cover places, vehicles, props and colour cards too: tell your agent "make a vehicle sheet for this ship, then the colour card for segment 2".
