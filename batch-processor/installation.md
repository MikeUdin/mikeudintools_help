# Installation and Activation

* **Supported Cinema 4D versions:** 2023–2027 (Windows x64 and macOS Universal 2: Apple Silicon & Intel).
* **macOS requirements:** Cinema 4D 2023–2025 builds require macOS 12 or later; Cinema 4D 2026 and 2027 builds require macOS 15.5 or later.

{% hint style="info" %}
If you are upgrading from the legacy Python version (1.x), remove or disable the old `batch_processor_*.pyp` plugin before launching Cinema 4D so it does not conflict with the C++ plugin (ID `1054130`).
{% endhint %}

### Windows installation

Quit all running Cinema 4D instances, run the Windows `.exe` installer supplied with the release (`BatchProcessor-2.0.0-Windows-Setup.exe`), and follow the installer prompts (accept the Windows administrator elevation prompt when asked). Select the Cinema 4D installation(s) where you want to install or update Batch Processor. The same installer also installs the required Visual C++ Redistributable if needed and supports uninstalling Batch Processor.

After installation completes, start Cinema 4D and open **Batch Processor** from the **Extensions** menu or via command search (`Shift+C`).

### Installation for macOS

Quit all running copies of Cinema 4D before installing or updating Batch Processor.

The macOS installer (`.pkg`) is **user-scoped only** — it installs into your Cinema 4D user `plugins` folder (`~/Library/Preferences/Maxon/Maxon Cinema 4D <year>_<hash>/plugins` or a custom folder such as `~/Documents`). Nothing is modified inside `/Applications`, and administrator privileges are not required.

Because the macOS installer and plugin are distributed without an Apple Developer ID signature or Apple notarization, macOS may warn that Apple cannot check them for malicious software. Proceed only if you trust the source of the package and are certain it has not been altered. Exact messages and button labels can vary with your macOS version. For more information, see [Apple's guide to safely opening apps](https://support.apple.com/en-us/102445).

#### 1. Open and allow the installer

1. In Finder, double-click the downloaded Batch Processor `.pkg` file. If macOS reports that the developer cannot be verified, click **OK** (or **Done**).
2. Open **System Settings > Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to the Batch Processor package message.
3. Confirm the security warning and click **Open** to launch the installer, then click **Continue**.

#### 2. Choose Install / Update and target folder(s)

1. Choose **Install / Update** (the same installer also offers **Uninstall**, which preserves your license and user settings).
2. The installer automatically detects your Cinema 4D user preferences folders in `~/Library/Preferences/Maxon/`. Select each installation where you want to install or update Batch Processor.
3. To install into a custom folder (for example in `~/Documents`), click **Add Custom Folder…**, pick the folder, and select the matching Cinema 4D version (`2023`–`2027`). The installer automatically registers that folder in Cinema 4D's `plugins.json` (**Preferences > Plugins > Search Paths**).
4. Click **Continue** to finish.

When installation finishes, the completion dialog provides quick actions to open **Privacy & Security Settings** or reveal the installed `batch_processor_cpp` folder in Finder.

#### 3. First launch in Cinema 4D (if macOS blocks `batch_processor_cpp.xlib`)

Because `batch_processor_cpp.xlib` is ad-hoc signed rather than notarized with an Apple Developer ID, macOS may block it the first time Cinema 4D tries to load it:

1. Start Cinema 4D and open **Batch Processor** via the **Extensions** menu or command search (`Shift+C`).
2. If macOS warns that `batch_processor_cpp.xlib` cannot be opened because the developer cannot be verified, quit Cinema 4D.
3. Open **System Settings > Privacy & Security** and scroll to the **Security** section.
4. Click **Allow Anyway** next to the `batch_processor_cpp.xlib` message.
5. Start Cinema 4D again and click **Open** if prompted.

#### Safety and unmanaged installations (macOS)

* The installer only updates or removes folders it created (marked with `.batchprocessor-installer-owned`).
* If an existing unmanaged `batch_processor_cpp` folder is found at the selected path, the installer stops without modifying it. Back up or remove that folder first.
* Avoid keeping duplicate copies of Batch Processor in both `/Applications/Maxon Cinema 4D <year>/plugins` and your user `plugins` folder at the same time.

### Activation

Open **Batch Processor** and go to **Help > Manage Licence** (the dialog also opens automatically on first launch if no active license is found). Enter your license key and click **Activate**; activation contacts the license service and requires an internet connection.

The same dialog offers **Deactivate** when the license is active. To move your license to another computer, deactivate on the old computer first when it is available, then activate on the new one. If deactivation is unavailable or activation fails, [contact support](https://mikeudin.net/about/).

{% hint style="warning" %}
**Upgrading from v1.x:** Existing customers can use their existing license key, but must activate it again in version 2.0.0 due to the upgraded AES-256 encrypted license storage format. If reactivation fails, [contact support](https://mikeudin.net/about/).
{% endhint %}
