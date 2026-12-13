Use **High Pass Smart Sharpen** to add edge contrast on a separate layer. The action uses Photoshop’s **High Pass** filter and **Overlay** blending. The word “Smart” refers to the editable Smart Object.

## Run the action

1. [Load the action set](Installation#load-an-action-set) from [High Pass Smart Sharpen.atn](https://github.com/lendres/Photoshop-Scripts-and-Actions/blob/main/src/High%20Pass%20Smart%20Sharpen/High%20Pass%20Smart%20Sharpen.atn).
2. Open an RGB image. Make the layers you want to sharpen visible, clear any selection and select the top layer so the result sits above the image.
3. In **Window > Actions**, expand **Lance**, select **High Pass Smart Sharpen** and press **Play**.
4. View at 100% and toggle the new layer to compare edges and fine detail.

## What changes

The action creates a layer, copies the visible RGB composite into it with **Apply Image**, desaturates it and converts it to a Smart Object. It sets the layer to **Overlay** and applies **High Pass** with a recorded radius of **3.1 pixels**. It does not run Photoshop’s Smart Sharpen filter.

## Adjust or remove the effect

- **Fine detail** — Double-click **High Pass** beneath the Smart Object to change the radius. If you see bright outlines around a roof against the sky, try a smaller radius.
- **Overall strength** — Lower the layer opacity. Use a layer mask to keep sharpening away from smooth areas such as skies.
- **Later edits** — The composite captures what was visible when you ran the action. If you change the underlying photo, remove the previous sharpening layer before running the action again.
- **Undo** — Hide or remove the new Smart Object to switch off the effect. Save a layered PSD to keep the filter editable.
