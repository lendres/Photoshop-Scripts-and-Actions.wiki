Run a script directly with **File > Scripts > Browse** each time you need it, or run its installer once to create an action in **Window > Actions**.

Already have an `.atn` file? [Load the action set](#load-an-action-set) directly.

| Method | Advantages | Trade-offs |
| --- | --- | --- |
| Run directly | No setup. Works from any accessible folder. Easy to try a script or use it occasionally. | You browse to the script every time. |
| Install an action | Play from the Actions panel or assign a function key. Convenient for repeated use. | The supplied installers require Windows. Actions store the full script path. After moving the folder, run the installer again. |

## Get the files

[Download the ZIP](https://github.com/lendres/Photoshop-Scripts-and-Actions/archive/refs/heads/main.zip) and extract it, or clone the [repository](https://github.com/lendres/Photoshop-Scripts-and-Actions). Find the tool under [src](https://github.com/lendres/Photoshop-Scripts-and-Actions/tree/main/src). Keep its folder together, including any settings files and helper files. Use a writable folder if you plan to edit presets.

See the [tool guides](Home) for filenames and document requirements. Use desktop Photoshop with scripting support.

## Load an action set

For a downloaded `.atn` file, use the Actions panel directly. No script installer is needed.

1. In desktop Photoshop, open **Window > Actions**.
2. Open the panel menu, choose **Load Actions**, select the `.atn` file and click **Load**. Avoid **Replace Actions**, which removes the current sets from the panel.
3. Expand the new set. The set name can differ from the filename. Check the [tool guide](Home) for the set name and document requirements.
4. Open the image, select the action within the set and click **Play**.

The standalone sets in this collection contain their recorded steps. Moving their source files after loading leaves the loaded actions usable. For an updated version, save any customizations and load the revised set. Script installers work differently because their actions reference external files.

See Adobe’s [guide to managing actions and action sets](https://helpx.adobe.com/photoshop/desktop/automate-tasks/automation-settings-and-presets/manage-actions-and-action-sets.html).

## Run directly

1. Open a document if the tool needs one.
2. Choose **File > Scripts > Browse** and select the working `.jsx` file. Skip files whose names start with `Install`.
3. Click **Open** and follow any prompts. Repeat these steps each time. On macOS, use this method for compatible scripts.

## Install actions on Windows

1. Put the folder where you plan to keep it. No document is needed for installation.
2. Choose **File > Scripts > Browse** and open the installer. Where both options exist, use `Install.jsx` for the whole set or an individual `Install … .jsx` file for just one tool.
3. After confirmation, open **Window > Actions**. Expand the new set, select the action and click **Play** when ready to use it. The script still displays its usual prompts.
4. Optionally, select the action and use the Actions panel menu to open **Action Options** and assign an available function key.

The installer creates a temporary action file, loads it into Photoshop and removes the temporary file. Keep the original scripts available. Each person should run the installer from their own copy.

## Update, move or remove script actions

- **Update in place.** Back up custom settings. Replace the script at the same path and the action uses the new version on its next run.
- **Move to another folder or drive.** Keep the original filenames and rerun the installer at the new location. Test the new set before deleting the old one. Reinstalling can create duplicate sets.
- **Remove an action.** Save any custom actions first. Select only the unwanted action or set in the Actions panel and use the trash icon. This leaves the files on disk. Direct use needs no uninstall.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Photoshop cannot find the script | Reconnect the drive, restore the expected filename or reinstall from the new folder. |
| Installer reports a missing file or include | Extract the complete tool folder. Check for a missing `.jsxinc` helper or an extra `.txt` extension. |
| No new item appears under File > Scripts | Look in **Window > Actions**. Running a script directly creates no menu item. |
| Script stops on an image | Check the tool guide for supported image modes and required layers or channels. |

## Optional menu setup

For a permanent **File > Scripts** entry, close Photoshop and copy the working scripts and their companion files to the version-specific folder below. Leave out installers. Restart Photoshop after adding, renaming or removing menu scripts.

- Windows — `C:\Program Files\Adobe\Adobe Photoshop <version>\Presets\Scripts`
- macOS — `/Applications/Adobe Photoshop <version>/Presets/Scripts`

This may require administrator access and can prevent saving settings. Use **Edit > Keyboard Shortcuts > Application Menus** to assign a shortcut to a menu script. To use it in a recorded action, choose **Insert Menu Item** from the Actions panel menu while recording and select the script from **File > Scripts**.
