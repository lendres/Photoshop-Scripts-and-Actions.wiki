Frequency separation lets you retouch broad color and tone separately from fine texture. For example, you can soften a patch of uneven skin color on the low-frequency layer while retaining pores on the high-frequency layer.

## Choose one action set

Both files load a set named **FX-Ray Retouch**. Load only one version so the actions that call other actions by name can find the intended set.

| File | When to use it | How to start |
| --- | --- | --- |
| [FX-Ray_Retouch_CC.atn](https://github.com/lendres/Photoshop-Scripts-and-Actions/blob/main/src/Frequency%20Separation%20-%20FX%20Ray/FX-Ray_Retouch_CC.atn) | Photoshop CC and later | **Simple Frequency Separation** or **Advanced Frequency Separation** selects the 8-bit or 16-bit workflow automatically. |
| [FX-Ray_Retouch_CS5.atn](https://github.com/lendres/Photoshop-Scripts-and-Actions/blob/main/src/Frequency%20Separation%20-%20FX%20Ray/FX-Ray_Retouch_CS5.atn) | Photoshop CS5 or manual selection | Match the **8Bit** or **16Bit** suffix to the document. Choose **Frequency Separation** for the basic setup or **Advanced Frequency Separation** for extra editing layers. |

[Load the action set](Installation#load-an-action-set) from the main folder. Ignore the files beginning with `._` inside `__MACOSX`. Keep the default action and set names because some steps use those names.

## Separate tone and texture

1. Start with a duplicate RGB document. Check **Image > Mode** for **8 Bits/Channel** or **16 Bits/Channel**. Select a pixel layer containing the full photo and clear any selection. The actions copy the selected layer, so a blank retouch layer will not work.
2. In **Window > Actions**, expand **FX-Ray Retouch**, select the appropriate action above and press **Play**.
3. In **Gaussian Blur**, preview at 100%. The recorded radius is **14 pixels**. Adjust it until fine texture disappears while larger shapes remain recognizable, then click **OK**.
4. Toggle the **Frequency Separation** group before retouching. The combined layers should closely match the original. If the appearance changes substantially, check the bit depth and source layer before continuing.

## Choose a layer to edit

| Layer | Use it for |
| --- | --- |
| **Low Frequency** | Broad areas of color, transitions and uneven lighting. |
| **High Frequency** | Small details such as hair, pores and fabric texture. |

The advanced workflow adds **Low Frequency Edit** and **High Frequency Edit** copies and runs **Create Check-Layer**. Work on the edit copies to keep the separated originals available.

## Other actions in the set

- **Frequency Separation 8Bit** and **Frequency Separation 16Bit** run the basic separation directly in either file.
- **Lock BG** targets the Background layer, names it **Original** and locks it. Use it only if the document has a Background layer.
- **Create Check-Layer** adds diagnostic views including **Skin Blemish**, **Solarize**, **Black/White** and **Invert**. Toggle the checks to inspect the image and hide them before export.
- **Dodge&Burn Layer** creates a neutral gray Soft Light layer. **Soft Light Layer** creates an empty Soft Light layer. Both use the name **Dodge&Burn**.

## Undo or start over

To compare with the original, hide the separation group and any diagnostic layers. To reverse the entire sequence, return to the state before playback in **Window > History** while it is still available. One undo may reverse only the last recorded step. Save a layered PSD if you want to continue editing later.
