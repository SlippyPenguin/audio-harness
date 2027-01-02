# Audio Harness

Tune your headphones for music and games. Set each app’s volume from the taskbar.

**[Download for Windows 11](https://github.com/SlippyPenguin/audio-harness/releases/latest/download/HeadphoneEQ-Setup.exe)** · [Install](#install) · [Watch the 26-second demo](demo.mp4)

Free for Windows 11 on Intel and AMD PCs. No account or separate EQ app needed.

[![Audio Harness switches from music to gaming and opens the volume mixer](demo.webp)](demo.mp4)

## Features

- **Headphone EQ.** Pick from over 6,000 headphone profiles. Switch outputs and the app remembers the EQ for each one.
- **Music.** Audio Harness learns from Apple Music. When a song starts, it can adjust the EQ by up to 1.5 dB. The EQ stays put for the whole song. Spotify support is still in testing.
- **Gaming.** Auto mode switches to a game’s EQ when you play. Open **Game settings** for audio tips specific to that game.
- **Mixer.** Right-click the tray icon to turn down one app. Lower your music during a game and the mixer remembers that level next time. When you quit, your usual volume comes back.
- **Discord voices.** Set the volume of each friend in your call. With Discord open, Audio Harness asks to connect the first time. Press **Authorize** once. For now this only works for people we invited.

## Install

**Windows audio protection.** To load its unsigned EQ, Audio Harness turns off a Windows protection for audio effects. Removing the EQ restores it unless Equalizer APO is still installed. Some devices can’t accept another audio effect. ARM PCs aren’t supported.

1. [Download the installer](https://github.com/SlippyPenguin/audio-harness/releases/latest/download/HeadphoneEQ-Setup.exe) and open `HeadphoneEQ-Setup.exe`. Windows may warn you because the installer is unsigned.
2. Choose **Install**, then **Done**. Finish any calls before the next step. Turning on the EQ briefly stops all audio.
3. Choose **Turn on**, approve the Windows prompt and pick your headphones.

<details>
<summary>See the install steps in pictures</summary>

![Four screens showing the download, Windows warning, installer and headphone picker](guide.png)

</details>

<details>
<summary>Upgrading from Headphone EQ</summary>

Headphone EQ updates to Audio Harness automatically. Choose **Switch** to move to the new EQ. If you use Equalizer APO for a microphone or another setup, keep it when the app offers to remove it.

</details>

## Help

- **Privacy.** Audio processing and settings stay on your PC. The app checks GitHub for updates, and talks to Discord if you connect it.
- **Report a bug.** Open **Settings → Report a bug → Copy**. Remove private details before [posting a public issue](https://github.com/SlippyPenguin/audio-harness/issues).
- **Uninstall.** Open **Windows Settings → Apps → Installed apps → Audio Harness**.

Headphone profiles come from [AutoEq](https://github.com/jaakkopasanen/AutoEq) by Jaakko Pasanen and the people who measured the headphones, including oratory1990 for the DT 990 Pro.
