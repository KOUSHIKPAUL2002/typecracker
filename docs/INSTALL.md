# Install Typecracker (Windows)

## Requirements

- Windows 10 or Windows 11, 64-bit (x64)
- Microsoft Edge WebView2 Runtime. It is already on Windows 11 and modern Windows 10, and the installer sets it up if it is missing.
- No admin rights for a normal install. Admin approval is requested only when you install fonts for **All users**.

## Install

1. Go to the [Releases page](https://github.com/KOUSHIKPAUL2002/typecracker/releases/latest) and download `Typecracker_<version>_x64-setup.exe`.
2. Optional: check the download. In PowerShell, run:
   ```powershell
   Get-FileHash .\Typecracker_<version>_x64-setup.exe -Algorithm SHA256
   ```
   The result must match the SHA-256 listed in the release notes.
3. Double-click the installer and follow the steps.
4. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**. This screen appears for installers from new publishers.
5. Launch Typecracker from the Start menu.

## First steps

- **Install fonts:** drop `.ttf`, `.otf`, `.ttc` or `.otc` files anywhere on the window. Choose per-user (no admin) or all users.
- **Watch a folder:** add a folder in the library and its fonts stay available while Typecracker is open.
- **Learn:** open the Learning Center for the 7 lessons and the Game Zone.
- **Edit:** open any font style in Font Studio. Your original font is never changed. Edits go to a working copy (`.ufo`) until you export or choose **Save & Install**.

## Updates

Open **Settings -> Updates**. Use **Check now**, or turn on **Check for updates on startup**. You can also pick an installer file directly with **Install .exe...**.

## Uninstall

Windows **Settings -> Apps -> Installed apps -> Typecracker -> Uninstall**.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Windows blocks the installer | Click **More info -> Run anyway**, and verify the SHA-256 first if you want. |
| Blank window on start | Install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and reopen. |
| A new font does not show in another app | Restart that app. Many apps read the font list only at launch. |
| Cannot change a system font | System fonts are locked by default. Unlock them in **Settings** if you really need to. |
| Watched fonts vanish after closing | Check the close-button behavior in **Settings**. "Keep in tray" keeps Typecracker, and your watched fonts, running. |

Building from source instead? See the README section **Building from Source & Running Tests**.
