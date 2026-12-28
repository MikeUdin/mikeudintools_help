# 🎛️ User Interface

Select a VariText object to see its controls in the Attribute Manager. It generates text splines that can be used with Cinema 4D spline workflows.

## Object

* **Text** accepts multiple lines.
* **Font** and **Font Style** select the font family and style. **Instance** selects a named variation; modifying an axis changes it to **Custom**.
* **Font Axis** contains the available design axes and the synthetic Scale X and Scale Y controls. See [Fonts and Preferences](settings.md).
* **Align** positions each line left, middle or right. **Height** controls text size.
* **Horizontal Spacing**, **Vertical Spacing** and **Word Spacing** adjust character, line and word spacing respectively.
* **Glyph Bounding Box** outputs glyph bounding boxes in place of outlines.
* **Fix Intersections** attempts to resolve intersecting outline contours. For example, try it on a glyph whose overlapping contours produce an unwanted fill or extrusion. Compare both settings: results depend on the font and shape, and processing can take longer. It cannot guarantee a correction for every outline.
* The standard spline controls, including Plane, Reverse and Intermediate Points, control the generated spline. See [Cinema 4D spline documentation](https://help.maxon.net/c4d/s26/en-us/Content/html/5420.html).

<figure><img src="../.gitbook/assets/image (12).png" alt="" width="375"><figcaption><p>Object Tab</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption><p>Fix Intersections option</p></figcaption></figure>

## Falloff

Use **Transform** / **Font Axes** to choose which axis's Field settings you are editing. Each axis has its own settings. **Enabled** enables its Field influence; when disabled, that axis uses its regular value. **Apply To** samples Fields per **Characters**, **Words** or **Lines**. **Pivot** positions the sampling point inside the chosen element; **Align Height** aligns sampling height to the line. **Fields** contains the Cinema 4D Field layers.

For an example, select a variable font with a weight axis. On Falloff select that axis, enable it, add a Linear Field, and move the Field across the text. Use **Options > Display > Sampling Center** to see the sampling points. Change Apply To to compare characters and words. **Color** sets the sampling-point display color; **Use Field Color** uses sampled Field colors for that display when available.

[Check out this tutorial how to use Fields ](videotutorials.md)

## Options and Bake

**Display** chooses **None**, **Glyph Advance Width**, or **Sampling Center** as viewport aids. For Sampling Center, the selected axis determines which points are shown.

Under **Bake to Spline**, set **Start** and **End**, then choose **Play Mode**: **Play**, **Loop**, or **Ping Pong**. **Loop** sets the repeat count for Loop and Ping Pong. Click **Bake** to sample the animation into a new spline with point-level animation (PLA). On success, the original generator is disabled. Progress appears in the status area; Escape requests cancellation. Check the result throughout the range before removing the source.

Changes in contour or point topology, including those caused by Fix Intersections, can affect a baked result. The implementation attempts to accommodate changing contours; compare the resulting spline with the original and simplify the animation or bake separate ranges if needed.

## Info and About

**Fonts Licensing Info** displays the notices supplied with bundled fonts. **About** opens a dialog showing the version and buttons for **Manage License...**, **Website**, **E-mail**, and **Help**. The resource does not expose the old Log or Feedback controls in this tab.
