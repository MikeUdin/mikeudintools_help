# Overview

To start working with the plugin, add the files you want to process to the queue. This can be done using the **File** menu, the toolbar buttons, or by dragging and dropping files and folders directly from _Windows Explorer_ or _macOS Finder_ into the queue list.

#### File menu

![](<../.gitbook/assets/image (6).png>)

* **Add Current Project** — queues the active document. If it has not been saved yet, you will be prompted to save it first.
* **Add File** — queues a user-selected file.
* **Add Folder** — queues all supported files from the selected folder (respecting _Include Sub-folders_ and _Filter by Import Format_).
* **Add From Clipboard** — queues all existing file paths from a newline-separated list copied to the clipboard.
* **Export Jobs as Txt** — exports the current jobs table to a tab-separated text file.
* **Load Preset** — loads a saved `.json` preset file, restoring queued files and all import, export, script, and log settings.
* **Save Preset** — saves the current queue and all plugin settings (including selected Import and Export formats) to a `.json` preset file.

{% hint style="info" %}
Starting with v2.0.0, presets are saved in a readable `.json` format. Legacy `.pdata` preset files from v1.x are no longer supported.
{% endhint %}

#### Jobs menu

![](<../.gitbook/assets/image (7).png>)

* **Start Processing** — starts processing jobs in the queue. Only jobs with the _Ready_ status are processed.
* **Stop Processing** — stops processing after the current step and leaves remaining jobs in _Ready_ status.
* **Delete** — removes selected jobs from the queue (also available via the `Delete` key).
* **Clear All** — clears the entire jobs queue.
* **Reset Job Status** — resets the status of selected jobs back to _Ready_.

#### Select menu

* **Select All** (`Ctrl+A` / `Cmd+A`) — selects all jobs in the queue.
* **Deselect All** (`Ctrl+Shift+A` / `Cmd+Shift+A`) — clears the current selection.
* **Invert Selection** (`Ctrl+I` / `Cmd+I`) — inverts the selection across all jobs.

#### Help menu

* **About** — displays information about the plugin and the installed version.
* **Online Help** — opens the plugin's online documentation in a web browser.
* **Feedback** — lets you send suggestions or bug reports to the developer.
* **Manage Licence** — opens the license activation and deactivation dialog.

#### Plugin window

The toolbar provides quick access to the most frequently used menu actions. The queue list displays all queued jobs across 8 columns (`Icon`, `Filename`, `Containing Folder`, `Size`, `Type`, `Output File`, `Spent Time`, and `Status`). You can click any column header to sort jobs, drag rows inside the list to reorder processing, or right-click a job to access the context menu: **Edit selected**, **Show in Finder/Explorer**, **Reset Status**, **Select Same Extension**, **Remove**, and **Remove All**.

##### Import options tab

* **Include Sub-folders** — include files inside subfolders when adding a directory with _Add Folder_ or drag-and-drop.
* **Filter by Import Format** — restrict imported files to the extensions matching the selected _Import Format_ (for Illustrator, both `.ai` and `.eps` are matched).
* **Import Format** — select the import format and click **Settings** to open its native import preferences in _Cinema 4D_.

##### Export options tab

* **Save in Same Location** — exported files are saved next to each source file instead of in _Output Folder_.
* **Disable Export** — skips saving the exported file (useful when running a User Script that modifies or merges scenes into the active document).
* **Collect Assets** — available when exporting to **Cinema 4D** (`.c4d`) format; saves each project together with its referenced assets.
* **Replace Existing Files** — if a file with the same name already exists in the destination directory, it will be overwritten (when disabled, unique filenames such as `name_1.ext` are generated automatically).
* **Apply User Script** — enables executing the Python script specified in the _Script Path_ field on every processed document.
* **Skip Missing Assets** — available when _Collect Assets_ is enabled; continues saving the project even if some referenced assets are missing.
* **Stop On Error** — stops queue processing when a file load or export error occurs.
* **Stop On Script Error** — stops queue processing if the user script raises an error.
* **Export Format** — select the target export format and click **Settings** to open its native export preferences in _Cinema 4D_. Changing format options (such as USD `.usdz`/`.usda`/`.usdc` or glTF `.gltf`/`.glb`) automatically updates the output file preview.
* **Output Folder** — destination path where exported files are saved.
* **Script Path** — path to the `.py` user script:
  * **`>`** — opens a quick menu listing all bundled scripts from `res/scripts/` as well as **Open User Scripts Folder**.
  * **`Script Options...`** — enabled when the selected script defines a `UserScriptDialog`; opens the script's options window.
  * **`...`** — browse for a custom `.py` script file on disk.

##### Log tab

* **User Script Log Only** — displays only the output printed by the user script for the selected jobs.
* **Clear Log When Reset** — clears a job's processing log when its status is reset using the _Reset Status_ button or _Jobs > Reset Job Status_.
* **Save to file** — saves the currently displayed log text to a `.txt` file.
