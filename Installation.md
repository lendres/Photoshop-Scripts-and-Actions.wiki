## Install Square Crop on Windows

1. [Download the ZIP](https://github.com/lendres/Photoshop-Scripts-and-Actions/archive/refs/heads/main.zip) and extract it, or clone the [repository](https://github.com/lendres/Photoshop-Scripts-and-Actions).
2. Put the **Square Crop** folder in its permanent location. Keep **Install.jsx** and **SquareWhite.jsx** together. If using a network drive, make sure Photoshop can access it.
3. In desktop Photoshop, choose **File > Scripts > Browse**. Select **Install.jsx** and click **Open**. No photo needs to be open.
4. After the confirmation, choose **Window > Actions**. Expand **Square Crop** to find **Square with white margins**.
5. Open a rectangular photo, select the action and press **Play**. Check the [examples and layer behavior](Square-Crop).

The installer loads a temporary action file and removes that file afterward. The action stores the full path to **SquareWhite.jsx**. Keep the script in place.

## Move or update the scripts

If the script path stays the same, replacing **SquareWhite.jsx** updates the action on its next run.

If the folder moves or the drive letter changes, run **Install.jsx** again from the new location. The installer leaves existing action sets alone. Test the newly added set before removing any obsolete copy from the Actions panel. Save custom actions before deleting a set.

## Troubleshooting

- **Script cannot be found** — Check that the drive is connected and the file has its original name. If its path changed, reinstall from the new folder.
- **No change after playback** — Check the canvas dimensions. Square images already meet the target.
- **Run once without installing** — With a photo open, choose **File > Scripts > Browse** and open **SquareWhite.jsx** directly.
