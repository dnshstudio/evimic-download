<h1 align="center">evimic: use your Android phone as a microphone for your PC</h1>

<p align="center"><img src="assets/hero.png" alt="evimic on Windows, showing a connected phone and the voice as an orange wave" width="100%"></p>

<p align="center">
<a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic-setup.exe"><img src="assets/download-windows.svg" alt="Download evimic for Windows" height="64"></a>
&nbsp;
<a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic.apk"><img src="assets/download-android.svg" alt="Download evimic for Android" height="64"></a>
</p>

<p align="center">You need both. Free, with no account and no ads.</p>

No microphone on your PC, or a bad one? Your phone already has a good one. evimic sends your voice to your Windows PC, and any program that lets you choose a microphone can use it: classes, calls, recordings, games, voice typing.

## How it works

<img src="assets/how-it-works.png" alt="You speak into the phone, evimic receives it on the PC, and your app listens to CABLE Output" width="100%">

## Set it up

1. **On the PC, install evimic.** Open `evimic-setup.exe`. Windows may warn you first; [here is why](#windows-says-it-protected-my-pc).
2. **Add the virtual mic.** evimic uses the free [VB-CABLE](https://vb-audio.com/Cable/) driver to appear as a microphone. evimic shows you where to get it. You install it once, as administrator, and restart the PC.
3. **On the phone, install evimic.** Open `evimic.apk`. Android asks you to allow installs from your browser or file app.
4. **Pair them.** Put both on the same Wi-Fi, then scan the QR code on the PC with evimic on the phone. You only do this once.
5. **Tap Start on the phone.** In your PC app, choose **CABLE Output** as the microphone.

<img src="assets/pair.png" alt="The pairing page of evimic on Windows with a QR code and a typed code" width="100%">

<sub>The QR code in this picture is scrambled and does not work.</sub>

**No Wi-Fi?** Connect the phone with a USB cable and turn on USB tethering in Android. This is also the steadiest connection.

## On the phone

<img src="assets/resting.png" alt="The resting screen on the phone with session time, delay, Mute and Stop" width="100%">

- Mute from the phone, or from the PC.
- Session timer and automatic stop, so the mic is not left on by accident.
- An equalizer and voice controls, light and dark looks, and several resting screens.

## On the PC

<img src="assets/settings.png" alt="evimic settings on Windows: sound, look, push to talk and shortcuts" width="100%">

- Three delay modes: **Lowest** for quick replies, **Balanced** for calls, **Smoothest** for uneven Wi-Fi.
- Push to talk, a mute shortcut, and echo reduction for when you use speakers.
- The real delay and every break in the sound, shown live.

## Your voice stays with you

- The sound goes straight from your phone to your PC. There is no server in between.
- Nothing is recorded, uploaded or analysed. There is no account.
- The connection is encrypted, and only phones you have paired can connect.
- The microphone turns on when you tap Start. If the connection drops, evimic tries to reconnect for up to 10 minutes. Stop ends it.

Read the [privacy policy](legal/privacy.txt).

## Questions

### Windows says it protected my PC

evimic does not have a paid code-signing certificate yet, so Windows does not know the publisher. The warning cannot tell a real copy from a changed one. If you downloaded it from this page, you can [check the file](#check-your-download), then click **More info** and **Run anyway**.

### Android will not install it

Allow **Install unknown apps** for the app you opened the file with, then try again. From 2027, Android may also ask for extra steps for apps from outside a store.

### The phone does not find the PC

Both must be on the same network, and not on a guest network. If Windows Firewall blocks evimic, the PC app shows a button to allow it.

### My voice breaks up

Choose **Smoothest**, move closer to the router, use its 5 GHz band, or connect a USB cable.

### How much delay is there?

It depends on your Wi-Fi and the mode you choose. evimic measures it and shows the figure while you talk.

### Is it open source?

No. evimic is free to use, and this page holds the downloads, not the source code. The open-source parts it uses are listed in the [licences](legal/licences.txt).

## Check your download

Each [release](https://github.com/dnshstudio/evimic-download/releases/latest) lists the SHA-256 of both files. In PowerShell:

```powershell
Get-FileHash .\evimic-setup.exe
```

If the result differs from the one on the release page, delete the file. Download evimic only from here or from the DNSH Studio website.

## Help

Found a problem? [Open an issue](https://github.com/dnshstudio/evimic-download/issues/new/choose) or write to contact@dnshstudio.com. For security problems, please read [SECURITY.md](SECURITY.md) first.

---

<sub>evimic 3.2 · © 2026 DNSH Studio. All rights reserved. · [Terms](legal/terms.txt) · [Privacy](legal/privacy.txt) · [Licences](legal/licences.txt)<br>
VB-CABLE is made by VB-Audio Software. It is a separate download with its own licence, and VB-Audio does not endorse evimic. Pictures show evimic 3.2; the PC pictures use a simulated phone.</sub>
