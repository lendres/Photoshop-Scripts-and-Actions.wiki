**Add Border** is a Photoshop script that adds a solid-color border around a photo: black, white or any custom color. The border is sized for the print size you intend to use, not for the file's resolution setting, so a 0.5 inch border is 0.5 inches when the photo is printed at the size you entered.

A companion script, **Remove Border**, undoes the border later by restoring the original crop. See [Restoring the original crop](#restoring-the-original-crop).

[Choose a run method](Installation). The [source folder](https://github.com/lendres/Photoshop-Scripts-and-Actions/tree/main/src/Add%20Solid%20Color%20Border) contains all three tools. Keep the files together in a writable folder.

Run **Install.jsx** once for the **Add Solid Color Border** set, or use individual installers for separate sets. Using both creates duplicate commands. Keep **ActionInstaller.jsxinc** beside the installers.

| Task | Direct script | Individual installer |
| --- | --- | --- |
| Add a border to an open photo | `Add Border.jsx` | `Install Add Border.jsx` |
| Manage widths and shapes without opening a photo | `Edit Border Presets.jsx` | `Install Edit Border Presets.jsx` |
| Restore a saved crop | `Remove Border.jsx` | `Install Remove Border.jsx` |

Each action has the same name as its direct script without the extension. Keep **Add Border Presets.txt** beside both the editor and Add Border. Back up custom presets before updating.

## What it does

1. **Asks for your settings in one dialog**
   - Units: inches or centimeters
   - Final photo size: width × height (the border is added *outside* this size)
   - Border width, either **Custom** (typed in) or **Preset** (chosen from a list). The control you aren't using is disabled. See [Border width presets](#border-width-presets).
   - Border shape: **Uniform** (the same width on all four sides) or **Keep aspect ratio**. See [Border shape](#border-shape). When a preset is selected, the preset sets the shape and this choice is disabled.
   - Border color: black (the default), white, or **Custom**. The custom color controls are only enabled while **Custom** is selected. For a custom color, type a hex value such as `#1A2B3C` or click **Choose...** to pick one in Photoshop's Color Picker. The custom color starts out as your current foreground color, and the swatch next to it shows the color. Picking a color doesn't change your foreground color.
2. **Reads the photo** – its current width and height in pixels.
3. **Works out the conversion rate** – the number of pixels per inch (or centimeter) for the width and for the height, by dividing the photo's pixels by the size you entered.
4. **Checks that the proportions match** – if the width and height rates differ by more than 0.2%, the photo's shape doesn't match the size you entered. The script stops and asks whether to:
   - use the **width** as the determining size,
   - use the **height** as the determining size, or
   - **quit** without changing anything.

   The message shows how far off the other side will be in each case.
5. **Converts the border to pixels** using the chosen rate. With **Keep aspect ratio**, it also works out the wider border for the photo's short sides.
6. **Expands the canvas** by the border on all four sides. The added area is blank and transparent; the script doesn't use Content-Aware Fill, Generative Expand or any other fill.
7. **Saves the original crop** as a selection named **No Border Crop**, marking the photo's area on the new canvas. See [Restoring the original crop](#restoring-the-original-crop).
8. **Adds a new layer named "Border"** at the top of the layer stack and fills only the new outer ring with the chosen color. The area over the original photo stays transparent.

The script finishes without a message. The only dialogs after the settings dialog are the width/height question in step 4 and error messages.

## Example

A photo that is 4000 × 5000 pixels, with a final size of 8 × 10 inches and a 0.5 inch black border:

- Width rate: 4000 ÷ 8 = 500 px/in. Height rate: 5000 ÷ 10 = 500 px/in. They match.
- Border: 0.5 in × 500 px/in = 250 px.
- New canvas: 4500 × 5500 px, which prints at 9 × 11 inches (8 × 10 photo plus the border).

## Border shape

**Uniform** adds the same border on all four sides. The bordered image then has a different aspect ratio from the photo (in the example above, the photo is 4:5 but the bordered image is 9:11).

**Keep aspect ratio** keeps the bordered image at the photo's aspect ratio. The width you enter is the **smallest** border: it's used on the photo's long sides (top and bottom of a landscape photo, left and right of a portrait one), and the border on the short sides is widened in proportion. For a photo that is W wide and H high, with W larger:

- top and bottom border = the width you entered, b
- left and right border = b × W ÷ H

so (W + 2 × b × W ÷ H) ÷ (H + 2b) = W ÷ H. Square photos get the same border on all sides either way. Pixel rounding can make the ratio differ very slightly.

This is for printing services that crop every upload to the aspect ratio of the size you order, such as WhiteWall. With a uniform border, part of the border on two sides would be cropped away; keeping the aspect ratio means nothing is cropped, and the extra border on the short sides is what the service trims or wraps.

Example: a 6000 × 4000 px photo (3:2) with a 100 px border gives 100 px at the top and bottom and 150 px at the left and right. The new canvas is 6300 × 4200 px, still 3:2.

## What it changes, and what it doesn't

The script only:

- expands the canvas to make room for the border (as blank, transparent canvas),
- saves the **No Border Crop** selection (an alpha channel, visible in the Channels panel),
- adds the "Border" layer, and
- if the photo is on a locked **Background** layer, turns it into a normal layer with the same name and the same pixels. A Background layer can't have transparent canvas around it, so without this Photoshop would fill the new area with a color.

It does **not** resample, crop or edit the photo, change the document's resolution setting, or touch any other layer. If width or height is used as the determining size, the border stays a fixed width and the other side of the photo simply comes out slightly larger or smaller than requested. The width/height question shows by how much before you choose.

All changes are recorded as a single history step named **Add Border**, so one **Edit › Undo** removes them.

## Restoring the original crop

The **No Border Crop** selection lets you get back to the photo without its border later, even after the file has been saved and reopened.

### With the Remove Border script

Open the bordered file and run **Remove Border**. The script:

1. finds the **No Border Crop** selection (if it's missing, it says so and changes nothing),
2. if the top layer is named **Border**, asks whether to delete it,
3. loads the selection and crops the canvas back to the original photo area, with **Delete Cropped Pixels** turned off. Pixels outside the restored canvas (for example, the border if you keep the Border layer) are hidden, and **Image › Reveal All** brings them back.

It finishes without a message. The changes are one history step named **Remove Border**, so one **Edit › Undo** reverses them. The **No Border Crop** selection is kept.

### By hand

1. Choose **Select › Load Selection**, pick **No Border Crop** as the channel, and click **OK**.
2. Select the **Crop** tool. The crop box fits the selection.
3. In the options bar, turn off **Delete Cropped Pixels**, then press **Enter**.
4. Delete or hide the **Border** layer.

The saved selection is stored in formats that keep alpha channels, such as PSD and TIFF. It isn't kept when you save as JPEG. Hidden pixels are likewise only kept in formats with layers, such as PSD and TIFF.

Because the resolution setting is left as it was, print the result at the overall size (your photo size plus the border on each side), or use your print dialog's scale-to-fit, to get the border at its intended size.

## Requirements

- Adobe Photoshop for Windows or macOS with script support (**File › Scripts**).
- An open document in RGB, CMYK, Grayscale or Lab mode. Bitmap, Indexed Color, Duotone and Multichannel documents aren't supported.

## Border width presets

The **Preset** list is read from a text file named **`Add Border Presets.txt`**, which must be in the **same folder as `Add Border.jsx`** (for example Photoshop's `Presets\Scripts` folder). The file is read each time the dialog opens, so changes take effect on the next run without restarting Photoshop.

Each line is one preset, written as the name, an equals sign, the width, and optionally the border shape:

```
WhiteWall Canvas, 4 cm (1.57 in) frame = 4.5 aspect
Narrow, 1 cm = 1 uniform
Medium = 2.5
```

- **Widths are always in centimeters**, whatever units you use in the dialog. When the dialog is set to inches, the list shows each preset converted to inches (for example, 5 cm shows as 1.969 in) and the script uses the converted value.
- The width is the border on **each side**, like the typed-in width.
- The word after the width sets the [border shape](#border-shape): `uniform` or `aspect` (keep aspect ratio). If it's left out, the preset is uniform. Upper or lower case both work.
- Decimals can use a period or a comma (`2.5` or `2,5`). The name can contain any text, including commas; everything after the last `=` is the width.
- Presets appear in the order they're listed. Blank lines and lines starting with `#` are ignored.
- If a line can't be read, the script lists it in a message and skips it. If the file is missing or has no presets, the **Preset** option is disabled.
- In the dialog, each preset shows its width in the current units and its shape, for example *WhiteWall Canvas, 4 cm (1.57 in) frame (1.772 in, keep aspect ratio)*. Selecting a preset sets the **Border shape** to match.

The supplied WhiteWall presets include 2.9 cm for a 2 cm frame, 4.5 and 5 cm alternatives for a 4 cm frame, and 8.5 cm for a 6 cm frame. The file also includes a uniform 5 cm option. Check the required wrap and trim allowances with the printer before ordering.

### Editing presets with the Edit Border Presets script

Run **Edit Border Presets** (no document needs to be open). A window lists the presets with their widths in centimeters and inches and their border shape:

- **Add...** opens a small dialog for the name, width and shape. The new preset goes below the selected one.
- **Edit...** (or double-click a preset) changes its name, width or shape.
- **Delete** removes the selected preset.
- **Move Up** / **Move Down** change the order shown in Add Border.

In the Add/Edit dialog you can enter the width in **cm** or **in**; switching the unit converts the number. Either way, it's saved in centimeters. **Shape** is **Uniform** or **Keep aspect ratio**; the editor always writes the word `uniform` or `aspect` after the width. Names can't be empty or start with `#`.

Nothing is written until you click **Save**. **Cancel** asks before discarding changes. When saving, comments are kept: the comment block at the top stays at the top, comments just above a preset stay with it (and are removed if that preset is deleted), and any lines that couldn't be read are kept as comments. If the file doesn't exist yet, Save creates it.

If the presets folder is read-only, save a copy when prompted. Place the updated file beside the scripts in a writable folder. If you move the scripts, rerun the installer there.

## Adjusting the tolerance

The 0.2% limit for width and height to count as matching is set near the top of `Add Border.jsx`:

```javascript
var MAX_RELATIVE_ERROR = 0.002; // 0.2%
```

Increase it if the script asks about mismatches too often, or decrease it to be stricter.
