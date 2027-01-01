# KUMAR TEF RADIO

Free update for TEF6686 / TEF6687 radios: new firmware for the radio and an Android app for your mobile. Based on PE5PVB v3.0.0.

> [!IMPORTANT]
> This version is entirely for you to test. Install it yourself and tell me what works and what does not, on the **[feedback page](https://github.com/zuhumar/KUMAR-TEF-RADIO/issues/new)** (free GitHub login needed), so that all problems are in one place. You install it at your own risk.

## Download

Switch your radio on and read the bottom of its screen. It tells you which file you need:

| The screen shows | Your radio | Download |
|---|---|---|
| **Patch v102** | TEF6686 | ⬇️ **[KumarTEF-3.5.zip (74 MB)](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.5/KumarTEF-3.5.zip)** |
| **Patch v102** | **Deepelec DP-666** | 🧪 **[KumarTEF-3.5-DP666.zip (72 MB)](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.5-dp666/KumarTEF-3.5-DP666.zip)** (test version) |
| **Patch v205** | TEF6687 | ⬇️ **[KumarTEF-3.4.zip (73 MB)](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.4/KumarTEF-3.4.zip)** |
| **Patch v101** | | ❌ Do not install |

Each zip has everything: radio firmware, Windows installer, Android app and the guide.

Only the new app, for both radios: **[KumarTEFRadio-2.0.apk (57 MB)](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.5/KumarTEFRadio-2.0.apk)**

3.5 is made for both tuners, but so far it has been tested only on a TEF6686.

**Deepelec DP-666:** I do not have this radio, so its file has not run on one yet. It is the same 3.5 with all its features except the IR remote, set for the touch screen, knob and number keys of the DP-666. Please test it and [tell me](https://github.com/zuhumar/KUMAR-TEF-RADIO/issues/new) what works.

Guide with pictures: [GUIDE_ENGLISH.pdf](GUIDE_ENGLISH.pdf) | All versions: [Releases](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases)

❌ **Do not install it on:**
- radios with an **ARS display**
- other radios with a touch screen, and Attaky radios (the Deepelec DP-666 only with its own file)
- radios without a normal ESP32 (4 MB)

## What is new

**Firmware 3.5 (TEF6686)**
- FM over Wi-Fi: the buzz is gone
- DRM: the radio lost 3 to 7 % of the signal on the way to the mobile. Now nothing is lost in a good Wi-Fi
- CW, RTTY and PSK: the sound over Wi-Fi was missing. Now it comes
- The radio sends its live spectrum of 40 kHz to the app
- Live spectrum: strong DRM signals were shown too small. This is corrected

**App 2.0**
- Live spectrum and waterfall on MW, SW, LW and DRM (needs firmware 3.5)
- DRM is now a key beside LW on the Remote page
- Type a frequency and tap OK. The arrows go from channel to channel

**Already since 3.4**
- Remote control from your mobile
- FM, MW, SW and LW sound on the mobile over Wi-Fi, without a cable
- DRM digital radio, decoded in the app
- Web server from the mobile alone, without a laptop: people anywhere in the world can listen to your radio
- Live spectrum and waterfall on the screen of the radio on MW, SW and LW (hold **BW** for the old meters)
- Names of FM stations without RDS, by your place

## Contents

1. [Install in the radio](#1-install-in-the-radio)
2. [Connect the radio to Wi-Fi](#2-connect-the-radio-to-wi-fi)
3. [Install the app](#3-install-the-app)
4. [Listen on your mobile](#4-listen-on-your-mobile)
5. [DRM digital radio](#5-drm-digital-radio)
6. [Live spectrum](#6-live-spectrum)
7. [Web server in your own Wi-Fi](#7-web-server-in-your-own-wi-fi)
8. [Your radio for the whole world](#8-your-radio-for-the-whole-world)
9. [If something does not work](#9-if-something-does-not-work)
10. [Go back to the original firmware](#10-go-back-to-the-original-firmware)

## 1. Install in the radio

You need a Windows PC and a USB **data** cable.

> [!WARNING]
> The settings and saved channels of the radio will be erased. Write them down first. Only if the radio has 3.4 already, they stay.

1. Download the zip for your radio on the PC ([see above](#download)). Right-click it and choose **Extract All**. Do not start anything from inside the zip.
2. Connect the radio to the PC with the USB cable and switch the radio on.
3. Open the extracted folder and double-click **flash.bat**. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
4. A list of COM ports comes. Type the number of your radio's port and press Enter.
5. It asks "Does your radio have a BOOT-button": type **n** first and press Enter.
6. Do not remove the cable until it says **Update completed**.

**Deepelec DP-666:** step 5 is different. Switch the radio on while you hold its **BOOT** button, then press a key on the PC.

| Problem | What to do |
|---|---|
| No COM port in the list | Use a data cable, not a charging cable. If it still does not come, install the USB driver: CP210x or CH340, whichever chip your radio has. |
| "Error uploading" | Start flash.bat again and answer **Y**. Hold the BOOT button, switch the radio on, then press any key. |

### After installing, if the screen or knob is not right

Switch the radio off. Hold the key given below and switch the radio on. Release the key when words come on the screen. Doing the same again changes it back.

| Problem | Hold this |
|---|---|
| Picture is upside down | **MODE** |
| Colours are wrong | **BW + BAND** |
| Knob turns the wrong way | **BW** |
| Knob jumps or does not work | **Press the knob** |
| Already installed on an ARS display | **MODE + press the knob** (not tested by me) |

**Deepelec DP-666** that had my normal 3.4 or 3.5 before: choose **Main settings → Device settings → Factory reset** once.

## 2. Connect the radio to Wi-Fi

1. On the radio, hold **MODE** for more than 1 second. Choose **Main settings → Connectivity & clock → Configure Wi-Fi**.
2. The radio makes its own Wi-Fi. Its name (**TEF_** and a number) is shown on the screen.
3. Connect your mobile to that Wi-Fi and open `http://192.168.4.1` in the browser.
4. Select your home Wi-Fi, type its password and tap **Save and Connect**.

The Wi-Fi must be **2.4 GHz**; the radio cannot see 5 GHz. It remembers up to 4 networks. Your mobile hotspot also works: add it once in the same way.

## 3. Install the app

Needs Android 8 or newer.

1. Open this page on your mobile and download [KumarTEFRadio-2.0.apk](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.5/KumarTEFRadio-2.0.apk). It is also inside KumarTEF-3.5.zip.
2. Tap the APK and install it, also over an older version of the app. If the mobile asks, allow "unknown sources".
3. Keep the mobile and the radio on the same Wi-Fi.
4. Open the app. It finds the radio by itself, and the light at the top turns green.

If it does not find the radio: open **Settings**, type the address of the radio and tap **Look again**.

## 4. Listen on your mobile

<img src="pics/remote_en.png" width="260" alt="The Remote page of the app">

On the **Remote** page, tap **Listen on this phone**. The sound comes over Wi-Fi and continues when the screen is off.

- FM is in stereo when the radio is set to Stereo.
- MUTE on the radio silences only the radio, not the mobile.
- Type a frequency (100.1 or 720) and tap **OK**. The arrows go to the next channel: FM 100 kHz, MW and LW 9 kHz, SW 5 kHz.
- Only one mobile or PC can listen directly at a time. For more people, use the web server.

## 5. DRM digital radio

<img src="pics/drm_en.png" width="260" alt="DRM on the Remote page of the app">

1. On the **Remote** page tap **DRM**, beside LW.
2. Tap a station, or type its frequency and tap **OK**. Green text means it is sending DRM with full power now.
3. Choose where you want the sound: on the mobile, on the radio, or both.
4. The sound starts when the SNR is above 11 dB. A long wire antenna outside helps the most.
5. **Stop DRM** puts the radio back to where it was.

DRM needs Wi-Fi; the USB cable is not enough. On old 32-bit mobiles DRM is not tested yet.

## 6. Live spectrum

<img src="pics/live_en.png" width="260" alt="Live spectrum and waterfall on the Remote page, 720 kHz in the evening">

On MW, SW, LW and DRM the **Remote** page shows the signals 20 kHz to both sides of your station, with a waterfall below.

- A spike with its kHz is a station. Tap it to go there.
- A flat block about 10 kHz wide with **DRM** above it is digital radio.
- Only a flat line at the bottom: no signal there.
- The arrows in the corner make the picture as large as the screen.

It needs firmware 3.5 and Wi-Fi. It does not come on FM, nor while you listen to MW or SW on the mobile: the radio can send only one of them.

## 7. Web server in your own Wi-Fi

<img src="pics/server_en.png" width="260" alt="The Web Server settings of the app">

Others can see and hear your radio in a browser. They need no app and no cable.

1. In the app, open **Settings** and switch on **Web Server**. An address and a PIN will come.
2. Tap **Send the address** and share it, for example on WhatsApp.
3. People on the same Wi-Fi open it in Chrome, Edge or Firefox. Up to 15 can listen at a time.
4. Everybody can look and listen. Only a person who has the PIN can change the station.

The app must keep running on the mobile. If it stops when the screen is off, open the mobile's **Settings → Battery → Kumar TEF Radio → No restrictions**.

## 8. Your radio for the whole world

<img src="pics/fmdx_en.png" width="260" alt="The Web page of the app while the server runs">

The FM-DX Webserver of FMDX.org runs inside your mobile. No laptop and no Raspberry Pi is needed.

**Get the tunnel login.** It is a service of FMDX.org for its supporters.

1. Become a supporter: [buymeacoffee.com/fmdx](https://buymeacoffee.com/fmdx)
2. Join their Discord, [discord.gg/ZAVNdS74mC](https://discord.gg/ZAVNdS74mC), and tell the Founders that you need a tunnel login.
3. They give you a **username** and a **token**. Ask them also which **region** and **subdomain** to use.

**Start the server.**

1. Switch on the mobile hotspot (2.4 GHz) and mobile data. Connect the radio to this hotspot (see part 2). At home, both can use the router.
2. In the app, open **Web** and type the region, username, token and subdomain.
3. Give your radio a name and tap **Take the place of this phone**. If you like, show it on the FMDX.org map.
4. Tap **Start the server**.
5. When it says **open, the whole world can reach it**, tap **Send** and share the address with your friends.

**Good to know**

- One listener uses about 58 MB of mobile data per hour at 128 kbit/s, and half of that at 64 kbit/s.
- All visitors hear the same station. If one person tunes, it changes for everybody. You can lock this under **Who may do what**.
- Keep the mobile on the charger, and tap **Allow** when the app asks about the battery.
- Use one login for one server only, not on a PC and the mobile together. Never share your token.

## 9. If something does not work

| What you see | What to do |
|---|---|
| The app keeps looking for the radio | Close the menu on the radio. Check that both are on the same Wi-Fi, not a guest Wi-Fi. |
| "This radio needs the new software (3.4) for that" | Install the firmware in the radio (part 1). |
| "Another phone or computer listens to this radio now" | Stop that one, or use the web server. |
| Sound comes with gaps | Keep the radio nearer to the router. |
| The radio itself is silent, and Seek does not stop | The squelch is too high. Turn its knob down, or on the radio: **Main settings → Use squelch → Off**. |
| "The picture of 40 kHz needs the software 3.5 in the radio" | Install 3.5 (TEF6686). With a TEF6687 the picture does not come yet. |
| FM is not in stereo | Tap Mono / Stereo on the Remote page. The signal must be strong enough. |
| "the XDR key is wrong" on the Web page | Type the XDRGTK password of your radio. It is `password` until you change it. |

## 10. Go back to the original firmware

Do not worry, you can always install again over USB. Download the official version from [PE5PVB's page](https://github.com/PE5PVB/TEF6686_ESP32/releases), install it in the same way, and choose **3 (Other models)**. On a Deepelec DP-666 choose **1 (Deepelec DP-666)**.

## For a PC or another web server

- Sound: `http://<address of the radio>:8000/` (WAV, 48 kHz stereo) or `rtsp://<address of the radio>:8000/`
- Control: XDRGTK protocol, port 7373. The password is `password` until you change it on the Wi-Fi page of the radio.
- On the radio: **Main settings → Audio settings → Audio output = Wi-Fi** (already set from the start).

## What is tested

- Firmware 3.5: one evening on one TEF6686 radio. Sound over Wi-Fi and USB, live spectrum, tuning, search and the connection for web servers.
- DRM with 3.5: BBC World Service on 17575 kHz was received and decoded.
- The spectrum of strong DRM signals is checked only by calculation: there is no such strong signal at my place. Please tell me how it looks near a DRM transmitter.
- Not tested with 3.5: the keys, the IR remote and Bluetooth.
- App 2.0: with the same radio from a PC. Please tell me how it works on your mobile.
- Firmware 3.4, app 1.8 and the web server: with a TEF6687.
- Deepelec DP-666: not tested on a real radio yet. The IR remote cannot work there, because the number keys use its pin.

## Thanks and licence

- Firmware: Sjef Verhoeven (PE5PVB) and team. Sound over Wi-Fi: superbar13 (SuperOmega). GPL v3, see [LICENSE](LICENSE).
- Web page: FM-DX Webserver by NoobishSVK and contributors (GPL v3), Node.js, frp, LAME.
- DRM decoder: Dream (GPL v2), Fraunhofer FDK AAC, FFTW, Speex.
- Station list: FMDX.org / FMLIST. Towns: GeoNames (CC BY 4.0). Font: Montserrat (OFL).

All licences are in LICENSES.txt inside the zip. For programmers: the source with all changes is in KumarTEF-3.5-source.zip, KumarTEF-3.5-DP666-source.zip and KumarTEF-3.4-source.zip on the [release pages](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases).

This software is free and comes without any warranty.
