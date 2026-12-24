<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.jpg"><img src="assets/hero.webp" width="100%" alt="An Android phone hanging in a studio microphone mount, with the evimic logo glowing on its screen. The mic you already carry."></picture></p>

<p align="center"><a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic-setup.exe"><img src="assets/button-windows.png" width="300" alt="Download evimic for Windows 10 and 11"></a> <a href="https://github.com/dnshstudio/evimic-download/releases/latest/download/evimic.apk"><img src="assets/button-android.png" width="300" alt="Download evimic for Android 8 and newer"></a></p>

# Use your Android phone as a microphone for your PC

evimic is a free app that turns an Android phone into a wireless microphone for a Windows 10 or 11 PC, over Wi-Fi or a USB cable. Speak into the phone, and your online classes, calls, recordings, games and voice typing hear you on the PC.

No account, no ads, no time limit. Install it on both the PC and the phone.

## How to connect your phone as a mic

1. **On the PC,** install evimic. It guides you to [VB-CABLE](https://vb-audio.com/Cable/), the free driver that makes your phone appear as a microphone in Windows. It needs administrator rights and one restart.
2. **On the phone,** install evimic and join the same Wi-Fi as the PC.
3. **Scan the code** on the PC. You do this once.
4. **Tap Start,** then choose **CABLE Output** as the microphone in the app you talk in.

**No Wi-Fi?** Plug the phone into the PC and turn on **USB tethering** in Android's settings. Your phone is now a USB microphone, and this is the steadiest way to connect.

## On your PC

<img src="assets/app-windows.jpg" width="100%" alt="evimic on Windows: the phone is live, with the sound wave, delay, breaks and delay modes on screen">

See that you are heard, how long your voice takes, and every break in the sound. If the Wi-Fi is rough, change the delay while you talk:

| Mode | Choose it when |
|---|---|
| **Lowest** | You want quick replies and your Wi-Fi is good |
| **Balanced** | You are in a class or a call |
| **Smoothest** | Your voice keeps breaking, and a little more delay is fine |

Push to talk, a mute shortcut and echo reduction for speakers are in the settings.

## On your phone

<img src="assets/app-android.jpg" width="100%" alt="The evimic resting screen on an Android phone, with session time, delay, and large Mute and Stop buttons">

The screen can rest, nearly black, while you talk. Mute and Stop stay large enough to hit without looking. An equalizer shapes your voice, and a timer can stop the mic if you forget.

## Where your voice goes

From your phone to your PC, encrypted, and nowhere else. We have no server that could receive it, and evimic saves no recordings. A phone can connect only after you have paired it.

The mic opens when you tap Start and closes when you tap Stop. If the connection drops, evimic keeps trying for up to 10 minutes. The [privacy policy](legal/privacy.txt) has the details.

## At a glance

| evimic | Android phone as a microphone for a Windows PC |
|---|---|
| **Price** | Free, with nothing locked and no ads |
| **Phone** | Android 8 or newer |
| **PC** | Windows 10 or 11, 64-bit |
| **Connection** | The same Wi-Fi, or a USB cable with USB tethering |
| **Works with** | Any Windows program that lets you choose a microphone |
| **Also needed** | VB-CABLE, a free virtual audio driver, installed once |
| **Privacy** | Encrypted from phone to PC. No account, no cloud, no recordings |
| **Not available for** | iPhone, Mac or Linux |

## Questions

<details>
<summary><b>My PC has no microphone. Can I just use my phone?</b></summary>
<br>

Yes, that is what evimic is for. Your phone's microphone is made for voice and can sit close to you, which matters more than most people expect. A good studio microphone will still sound better. For a class, a call or a quick recording, try the one you already own before you buy one.
</details>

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

It depends on your Wi-Fi, so evimic measures it on your own connection and shows it live. One real example: after two hours on our home Wi-Fi in Smoothest mode, the slowest of the three, the phone showed 104 ms, about a tenth of a second. Yours can be lower or higher. For the shortest delay, use Lowest with a USB cable or the 5 GHz band.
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
<summary><b>When is evimic the wrong choice?</b></summary>
<br>

If you use an iPhone, a Mac or Linux, because evimic is made only for Android and Windows. If you may not install a driver on the PC, for example at work or in a computer lab. If you want open-source software. And if you are recording music, a real microphone is the better tool.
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

Copyright © 2026 DNSH Studio. All rights reserved. VB-CABLE is made by VB-Audio Software, which does not endorse evimic. The PC picture uses a simulated phone, and the studio mount is an illustration, not something you need.
