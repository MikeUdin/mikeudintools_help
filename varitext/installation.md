# 🛠️ Installation and Activation

* **Supported Cinema 4D versions:** 2023–2027 (Windows x64 and macOS Universal 2: Apple Silicon & Intel).
* **macOS requirements:** Cinema 4D 2023–2025 builds require macOS 12 or later; Cinema 4D 2026 and 2027 builds require macOS 15.5 or later.

## Windows installation

Quit all running Cinema 4D instances, run the Windows `.exe` installer supplied with the release (`VariText_1.8-Setup.exe`), and follow the installer prompts (accept the Windows administrator elevation prompt when asked). Select the Cinema 4D installation(s) where you want to install or update VariText. The same installer also installs the required Visual C++ Redistributable if needed and supports uninstalling VariText.

After installation completes, start Cinema 4D and find **VariText** using command search (`Shift+C`).

## Installation for macOS

Quit all running copies of Cinema 4D before installing or updating VariText.

The macOS installer (`.pkg`) is **user-scoped only** — it installs into your Cinema 4D user `plugins` folder (`~/Library/Preferences/Maxon/Maxon Cinema 4D <year>_<hash>/plugins` or a custom folder such as `~/Documents`). Nothing is modified inside `/Applications`, and administrator privileges are not required.

Because the macOS installer and plugin are distributed without an Apple Developer ID signature or Apple notarization, macOS may warn that Apple cannot check them for malicious software. Proceed only if you trust the source of the package and are certain it has not been altered. Exact messages and button labels can vary with your macOS version. For more information, see [Apple's guide to safely opening apps](https://support.apple.com/en-us/102445).

### 1. Open the installer

In Finder, double-click the downloaded VariText `.pkg` file. If macOS reports that the developer cannot be verified, click **OK** (or **Done**).

![macOS warning that the VariText installer is from an unidentified developer](../.gitbook/assets/varitext-macos-install-1.jpg)

### 2. Allow this installer to open

Open **System Settings > Privacy & Security** and scroll down to **Security**. Find the message about the VariText package and click **Open Anyway**. If the button is not visible, try opening the package again and return to this screen.

![Privacy and Security settings showing Open Anyway for the blocked VariText package](../.gitbook/assets/varitext-macos-install-2.jpg)

### 3. Confirm the security warning

Read the warning. If you trust the package and want to continue, click **Open**.

![Confirmation dialog asking whether to open the unverified VariText installer](../.gitbook/assets/varitext-macos-install-3.jpg)

### 4. Start VariText Setup

In the macOS Installer, click **Continue** and follow the prompts.

![VariText Setup Installer introduction screen with Continue button](../.gitbook/assets/varitext-macos-install-4.jpg)

### 5. Choose Install / Update

When the **VariText Setup** dialog appears, choose **Install / Update**. The same installer also offers **Uninstall**, which preserves your license, user settings, and shared resources in `~/Library/Application Support/VariText/Resources`.

![VariText Setup dialog showing Install / Update and Uninstall actions](../.gitbook/assets/varitext-macos-install-5.jpg)

### 6. Choose your user `plugins` folder(s)

1. The installer automatically detects your Cinema 4D user preferences folders in `~/Library/Preferences/Maxon/` (excluding `c4dpy` / Commandline folders). Select each installation where you want to install or update VariText.
2. To install into a custom folder (for example in `~/Documents`), click **Add Custom Folder…**, pick the folder, and select the matching Cinema 4D version (`2023`–`2027`). The installer automatically registers that folder in Cinema 4D's `plugins.json` (**Preferences > Plugins > Search Paths**).
3. Click **Continue**.

When installation finishes, the confirmation dialog provides two quick actions:

* **Open Privacy & Security Settings** — opens macOS Privacy & Security directly.
* **Open Plugins Folder in Finder** — reveals the installed `vari_text_cpp` folder.

### 7. First launch in Cinema 4D (if macOS blocks `vari_text_cpp.xlib`)

Because `vari_text_cpp.xlib` is ad-hoc signed rather than notarized with an Apple Developer ID, macOS may block it the first time Cinema 4D tries to load it:

1. Start Cinema 4D and use command search (`Shift+C`) to look for **VariText**.
2. If macOS warns that `vari_text_cpp.xlib` cannot be opened because the developer cannot be verified, quit Cinema 4D.
3. Open **System Settings > Privacy & Security** (or click **Open Privacy & Security Settings** from the installer completion dialog).
4. Scroll to the **Security** section and click **Allow Anyway** next to the VariText message.
5. Start Cinema 4D again and click **Open** if prompted.

### Safety and unmanaged installations (macOS)

* The installer only updates or removes folders it created (marked with `.varitext-installer-owned`).
* If an existing unmanaged `vari_text_cpp` folder is found at the selected path, the installer stops without modifying it. Back up or remove that folder first.
* Avoid keeping duplicate copies of VariText in both `/Applications/Maxon Cinema 4D <year>/plugins` and your user `plugins` folder at the same time.

## Activation

Open a VariText object's **Info > About > Manage License...**. Enter your license key and click **Activate**; activation contacts the license service and requires an internet connection.

The same dialog offers **Deactivate** when the license is active. For a move to another computer, deactivate on the old computer first when it is available, then activate on the new one. If deactivation is unavailable or activation fails, [contact support](https://mikeudin.net/about/). Existing customers can use their existing license key, but must activate again in version 1.8. If reactivation fails, contact support.

![Info > About > Manage License and the activation or deactivation dialog](../.gitbook/assets/Varitest_Activate.jpg)
