# Troubleshooting

**VariText does not appear.** Restart Cinema 4D after installation. Check that the package matches your Cinema 4D version and platform, review Cinema 4D's plug-in search paths, and inspect the Console for loading errors. Remove duplicate copies from active paths before restarting.

**A font is missing.** Check the font's location and the **Include System Fonts** and **Include Non-Variable Fonts** options. Add its folder to **Search Paths** if appropriate and click **Refresh Fonts**. Enable **Log Font Scanner** and refresh again to inspect `font_scan.log`. See [Fonts and Preferences](settings.md).

**Activation fails or the old computer is unavailable.** Check your internet connection and the key entered in **Info > About > Manage License...**. If deactivation or activation still fails, contact support. Do not send your license key in screenshots or logs.

**Contours or extrusion look wrong.** Compare the result with **Fix Intersections** on and off. Try another font or simplify the text; inspect problem glyphs individually. Some outlines cannot be corrected automatically.

**Bake was cancelled or looks different.** Retry over a shorter range and inspect several frames against the source. Changes in outline topology or intersection correction can affect the result. Keep the original VariText object until you have checked the bake.

For help, use **Info > About > E-mail** or [contact support](https://mikeudin.net/about/). Include the VariText version, Cinema 4D version, operating system, the steps to reproduce and any relevant Console or font-scan messages. Remove license keys, personal paths and other private information before sharing screenshots or logs.
