# ⚙️ Fonts and Preferences

<figure><img src="../.gitbook/assets/image (9).png" alt="Cinema 4D Preferences"><figcaption></figcaption></figure>

Open Cinema 4D Preferences and select **VariText**. The current C++ version scans bundled font files, optional system fonts and folders you specify.

* **Include System Fonts** includes fonts found in system font locations. Default: on.
* **Include Non-Variable Fonts** includes eligible ordinary fonts as well as variable fonts. Default: off.
* **Custom Font Paths > Search Paths** supplies additional font folders. Add folders through the path control; the scanner accepts entries separated by a newline or semicolon. The default is empty.
* **Refresh Fonts** rescans and refreshes descriptions of VariText objects in the active document. Use it after changing paths or inclusion settings.
* **Log Font Scanner** records scan details; default: off. **Log Folder** selects where `font_scan.log` is written. Its default is the `plugins/Varitext` folder alongside the Cinema 4D preferences folder.

In the object's **Object** tab, choose **Font**, then **Font Style**. **Instance** selects a named variation when the font supplies one. Editing an axis changes the selection to **Custom**. Variable fonts provide their own axes, such as weight or width. Ordinary fonts do not have those variable-font axes.

VariText also provides synthetic **Scale X** and **Scale Y** controls. They scale outlines independently of the font's own design axes; negative values can mirror the outlines. They are not substitutes for a font designer's width or weight variations.

If a font is missing, verify its folder or system installation, enable the relevant inclusion option, click **Refresh Fonts**, and recheck Font and Font Style. To investigate further, enable scanner logging and refresh again. Font files and their use remain subject to their own licenses; check the terms supplied with each font. Bundled font notices are available under the object's **Info > Fonts Licensing Info**.
