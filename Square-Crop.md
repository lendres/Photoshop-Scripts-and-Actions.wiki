Square Crop keeps the entire current frame. It expands the shorter side of the canvas to match the longer side, centers the photograph, and fills the two new margins with white. The image stays at its original pixel size.

Open a photo and [choose a run method](Installation). In `src/Square Crop`, run **SquareWhite.jsx** directly or use **Install.jsx** to create **Square Crop > Square with white margins** in the Actions panel.

## Landscape

A 1536 × 1024 image gains 256 pixels above and below. The result is 1536 × 1536.

| Before | After |
|:---:|:---:|
| ![Red sailboat on an alpine lake](images/landscape-before.jpg) | ![Same view with white margins above and below](images/landscape-after.jpg) |

## Portrait

A 640 × 1024 portrait crop gains 192 pixels on each side. The result is 1024 × 1024.

| Before | After |
|:---:|:---:|
| ![Vertical crop of the sailboat and reflection](images/portrait-before.jpg) | ![Vertical view with white margins on the left and right](images/portrait-after.jpg) |

These examples use an AI-generated photograph. Photoshop produced both square images by running the action. The previews are scaled to fit the page.

## Working with the layers

- Both margins share one **White margins** layer at the top of the stack. Its center is transparent. Hide the layer to see what lies underneath, including any previously hidden pixels outside the old canvas.
- If the document has a locked Background, the script converts it to a regular layer. It also clears the active selection. Save a layered PSD to keep the margins editable.
- To restore the previous canvas size, undo **Square with white margins**. Hiding the layer alone leaves the square canvas in place.

## Other image sizes

Square images stay unchanged. If the difference between the dimensions is odd, the extra pixel goes on the right or bottom. For example, 801 × 600 gains 100 pixels above and 101 below.

Use an RGB, CMYK, grayscale, or Lab document.
