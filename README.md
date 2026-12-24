<p align="center"><img align="top" src="assets/hero.svg" width="100%" alt="evimic, the mic you already carry. A cable runs from an Android phone into a Windows PC."><a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic-setup.exe"><img align="top" src="assets/button-windows.png" width="50%" alt="Download evimic for Windows 10 and 11"></a><a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic.apk"><img align="top" src="assets/button-android.png" width="50%" alt="Download evimic for Android 8 and newer"></a></p>

# Use your Android phone as a microphone for your PC

evimic turns the phone in your pocket into a wireless microphone for Windows, over Wi-Fi or a USB cable. Speak into the phone, and your classes, calls, recordings, games and voice typing hear you on the PC.

It is free. No account, no ads, no time limit. You need both downloads: one for the PC, one for the phone.

## How to connect your phone as a mic

1. **Install evimic on the PC**, then let it guide you to the free [VB-CABLE](https://vb-audio.com/Cable/) driver. That driver is what makes your phone show up as a microphone in Windows. It needs administrator rights and one restart.
2. **Install evimic on the phone** and open it on the same Wi-Fi as the PC.
3. **Scan the code** that the PC shows. The two remember each other after that.
4. **Tap Start**, and choose **CABLE Output** as the microphone in the app you want to talk in.

<img src="assets/pair.png" width="100%" alt="Pairing an Android phone with a Windows PC by scanning a QR code once. The code shown is only an example.">

## Phone as a USB microphone, without Wi-Fi

Plug the phone into the PC, turn on **USB tethering** in Android's settings, and tap Start. The sound now travels through the cable. Use this when the Wi-Fi is crowded, or when there is none.

## When your voice breaks up

<img src="assets/delay.png" width="100%" alt="Three cables with more and more slack: Lowest, Balanced and Smoothest delay modes">

Wi-Fi does not deliver sound evenly. evimic can hold your voice back for a moment so that a late piece still arrives in time. You decide how much:

| Mode | Choose it when |
|---|---|
| **Lowest** | You want quick replies and your Wi-Fi is good |
| **Balanced** | You are in a class or a call |
| **Smoothest** | Your voice keeps breaking, and a little more delay is fine |

You can switch while you talk. The PC shows the real delay and counts every break, so you can see what helped.

## Where your voice goes

<img src="assets/privacy.png" width="100%" alt="Nobody in the middle: one cable from the phone straight to the PC">

From your phone to your PC, encrypted, and nowhere else. We have no server that could receive it, and evimic saves no recordings. A phone can connect only after you have paired it.

The mic opens when you tap Start and closes when you tap Stop. If the connection drops, evimic keeps trying for up to 10 minutes, so tap Stop when you are done. The [privacy policy](legal/privacy.txt) has the details.

## Made for long sessions

<img src="assets/resting.png" width="100%" alt="The evimic resting screen on an Android phone: session time, delay, and large Mute and Stop buttons">

The phone can rest on a nearly black screen while you talk, with two buttons you can hit without looking. You also get push to talk, a mute shortcut on the PC, an equalizer, echo reduction for speakers, and a timer that stops the mic if you forget.

## Good questions

<details>
<summary><b>Why does Windows warn me when I open the installer?</b></summary>
<br>

Because we have not bought a code-signing certificate yet, and Windows does not know us. The warning is fair: it cannot tell our file from a changed copy. So check first. Run this in PowerShell and compare the result with the number on the [release page](https://github.com/dnshstudio/evimic-download/releases/latest):

```powershell
Get-FileHash .\evimic-setup.exe
```

If they match, click **More info**, then **Run anyway**. If they do not, delete the file.
</details>

<details>
<summary><b>I am connected, but my app hears nothing. What did I miss?</b></summary>
<br>

Almost always the microphone choice. Open the sound settings of the app you are talking in and pick **CABLE Output**, not CABLE Input. Then check that evimic does not say "Muted" on the phone. If evimic's wave moves on the PC, your voice has arrived there, and the setting in the other app is the one to look at.
</details>

<details>
<summary><b>My phone cannot find the PC. Why?</b></summary>
<br>

They are probably on different networks. Guest Wi-Fi and many college or office networks keep devices apart, even when both show the same name. Try your home Wi-Fi or a USB cable. If Windows Firewall is the reason, evimic on the PC shows a button to allow it.
</details>

<details>
<summary><b>How much delay should I expect?</b></summary>
<br>

We will not promise a number, because your Wi-Fi decides most of it. evimic measures the delay on your own connection and shows it live. For the shortest delay, use Lowest with a USB cable or the 5 GHz band.
</details>

<details>
<summary><b>Will the other side hear my PC's speakers?</b></summary>
<br>

They can, because the phone hears the room. Headphones solve it completely. Without them, turn on echo reduction in the PC settings. Your voice may sound a little thinner while both sides talk.
</details>

<details>
<summary><b>What does Android ask for, and why?</b></summary>
<br>

The microphone, for your voice. The camera, only to scan the pairing code; you can type the code instead. Notifications, so that you can always see and stop a running mic. Android also asks you to allow installs from outside a store. From 2027 it may add more steps for apps like this one.
</details>

<details>
<summary><b>Does it work with iPhone, Mac or Linux?</b></summary>
<br>

No. evimic is made for Android phones and Windows PCs.
</details>

<details>
<summary><b>Is it open source? How do I know it is the real app?</b></summary>
<br>

It is free, but not open source. This page holds the official downloads. The Android app carries our signature, and its fingerprint is in [SECURITY.md](SECURITY.md). The open-source parts we use are named in the [licences](legal/licences.txt).
</details>

## Talk to us

Something broken or unclear? [Tell us what happened](https://github.com/dnshstudio/evimic-download/issues/new/choose), or write to contact@dnshstudio.com.

---

**evimic 3.2** by DNSH Studio · [All releases](https://github.com/dnshstudio/evimic-download/releases) · [Terms](legal/terms.txt) · [Privacy](legal/privacy.txt) · [Licences](legal/licences.txt) · [Security](SECURITY.md)

Copyright © 2026 DNSH Studio. All rights reserved. VB-CABLE is made by VB-Audio Software, which does not endorse evimic. The PC pictures use a simulated phone.
