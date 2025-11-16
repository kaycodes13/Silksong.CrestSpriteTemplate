# Silksong Crest Sprite Template

This is a template you can use while designing the inventory sprites for a Silksong crest to make sure everything is the correct size and will line up correctly in-game.

## What each file is:

`crest_template.png` and `crest_template_with_grid.png` are the layout of the in-game crest selection menu, sized accurately to the sprites you'll create. The red cross in the middle represents the center-point of the crest sprite.

The files `slot.png` and `slot_with_arrow.png` represent filled in tool slots, also sized accurately to the sprites you'll create. The dot in the middle of them is their center point.

`crest_template.clip` and `crest_template.psd` include the base template, grid, and slots as different layers.

## How to use them

### Designing:

1. Import the crest templates and slots into your preferred art program. Or alternatively, open the `.psd` or the `.clip` file in your preferred art program. Do NOT change the size or resolution of the template.
2. Draw your crest's regular and silhouette sprites so that the crest and all of its slots fit within the yellow box. Use the slot images as placeholders for the slots themselves to make sure your design leaves enough room for them.
3. Create your crest's glow sprite; this one can extend beyond the borders of the yellow box.
4. Export the crest glow as a transparent `.png` at the template's original size. Make sure the template and slots are hidden when you export.
5. Crop the image to be exactly the size of the inside of the yellow box, and export the regular and silhouette sprites as transparent `.png`s. Make sure the template and slots are hidden when you export.
6. Save a version where you can see the slot placeholders and the grid, but not the crest itself.

### Coding:

All three sprites' pivot points should be their exact centers; i.e. `new Vector2(0.5f, 0.5f)`.

The pixels-per-unit values to use for each sprite are:
* Regular: `100`
* Silhouette: `200`
* Glow: `284`

The grid squares in the template are 1x1 in unity units. The red cross is at coordinate (0,0); negative values are down and to the left, positive values are up and to the right. The positions of the slots' center points on the template grid are the coordinates each slot should have in-game.
