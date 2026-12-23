# Familiar for Windows

[Download Familiar Setup for Windows x64](https://github.com/hasiradooo/Familiar-releases/releases/latest/download/Familiar-Setup.exe) · [Portable executable](https://github.com/hasiradooo/Familiar-releases/releases/latest/download/Familiar.exe) · [Release notes](https://github.com/hasiradooo/Familiar-releases/releases/latest)

This repository hosts official Windows downloads and release notes for [Familiar](https://familiar.art).

> [!NOTE]
> **Seeing “Windows protected your PC”?**
>
> You may see this screen even if you downloaded Familiar directly from here. We haven’t digitally signed the installer or the app yet, so Windows shows **Unknown publisher**. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) also checks the file’s reputation. Each unsigned update starts with no download history. This message alone doesn’t mean Windows found malware.
>
> If you’re unsure, choose **Don’t run**. You can [check your download](#check-your-download) before opening it.

## Getting started

Run **Familiar-Setup.exe** and choose who can use Familiar.

- **All users** is recommended for a shared PC. Setup defaults to Program Files. Each Windows account has its own data. Windows asks for administrator approval to install and update the app.
- **Install for me only** lets you choose the app and data folders. Keep the suggested data folder to reuse your preferences, window position and inbox state. Updates do not require administrator approval in a writable folder.

To run Familiar without installing it, save **Familiar.exe** in a folder you can write to. Uninstalling Familiar keeps your local data. Saved sign-ins stay in Windows Credential Manager.

Familiar is in closed beta. Registration requires an invitation.

## Updating

**From v0.2.2 onward**, Familiar checks GitHub when you open the app and while you work. It downloads new releases in the background and checks the file size and SHA-256 digest. When **Update ready** appears, save your work and choose **Restart now**. For a shared installation, choose **Install and restart** and approve the Windows prompt. You can also update later from **Settings → About Familiar**.

**Using v0.2.0 or v0.2.1?** Go to **Settings → About Familiar → Check for updates**. Choose **Download and update**. Once you see **Update installed**, close and reopen Familiar. This keeps your current installation folder.

## Check your download

You can check that your file matches the one we published without opening it.

1. Find your version in [Familiar’s GitHub releases](https://github.com/hasiradooo/Familiar-releases/releases). Look for **SHA-256** and the file you chose, either `Familiar-Setup.exe` or `Familiar.exe`.
2. In File Explorer, right-click your downloaded file and choose **Copy as path**. On older Windows versions, hold **Shift** while right-clicking.
3. Open PowerShell. In the example below, replace the quoted path with the one you copied, then press **Enter**.

   ```powershell
   (Get-FileHash -LiteralPath "C:\Users\Alex\Downloads\Familiar-Setup.exe").Hash
   ```

4. Compare the full result with the SHA-256 value for that file. Uppercase and lowercase letters count as a match.

A match confirms you have the same file we published. If the values differ or Windows reports a specific threat, **don’t run the file**. Choose **Don’t run** and [contact us](#feedback) if you’re unsure.

## Feedback

Use **Settings → About Familiar → Copy version** and include that version and steps to reproduce the issue in your report.

- [Report bugs on Discord](https://discord.gg/DW8rqjmpPZ)
- [Report bugs in the Telegram community](https://t.me/familiar_art_community)
- [Follow announcements on Telegram](https://t.me/familiar_art_news)
