# KUMAR TEF RADIO 3.4 + App 1.8

Free update for TEF6686 / TEF6687 radios: new firmware for the radio and an Android app for your mobile. Based on PE5PVB v3.0.0.

> [!IMPORTANT]
> This version is entirely for you to test. Install it yourself and tell me what works and what does not, on the **[feedback page](https://github.com/zuhumar/KUMAR-TEF-RADIO/issues/new)** (free GitHub login needed), so that all problems are in one place. You install it at your own risk.

## Download

### ⬇️ [KumarTEF-3.4.zip (73 MB)](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/download/v3.4/KumarTEF-3.4.zip)

This one file has everything: radio firmware, Windows installer, Android app and the guide.

Guide with pictures: [GUIDE_ENGLISH.pdf](GUIDE_ENGLISH.pdf) | All versions: [Releases](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases)

## First check: is it for your radio?

✅ **Yes**, if both are true:
- It is a TEF6686 or TEF6687 radio with a normal ESP32 (4 MB), without a touch screen.
- When you switch the radio on, the bottom of the screen shows **Patch v102** or **Patch v205**.

❌ **Do not install it on:**
- radios with an **ARS display**
- radios that show **Patch v101**
- Deepelec DP-666 and Attaky radios

## What is new

- Remote control from your mobile
- FM, MW, SW and LW sound on the mobile over Wi-Fi, without a cable
- DRM digital radio, decoded in the app
- Web server from the mobile alone, without a laptop: people anywhere in the world can listen to your radio
- Live spectrum and waterfall on MW, SW and LW (hold **BW** for the old meters)
- Names of FM stations without RDS, by your place

## Contents

1. [Install in the radio](#1-install-in-the-radio)
2. [Connect the radio to Wi-Fi](#2-connect-the-radio-to-wi-fi)
3. [Install the app](#3-install-the-app)
4. [Listen on your mobile](#4-listen-on-your-mobile)
5. [DRM digital radio](#5-drm-digital-radio)
6. [Web server in your own Wi-Fi](#6-web-server-in-your-own-wi-fi)
7. [Your radio for the whole world](#7-your-radio-for-the-whole-world)
8. [If something does not work](#8-if-something-does-not-work)
9. [Go back to the original firmware](#9-go-back-to-the-original-firmware)

## 1. Install in the radio

You need a Windows PC and a USB **data** cable.

> [!WARNING]
> The settings and saved channels of the radio will be erased. Write them down first.

1. Download **KumarTEF-3.4.zip** on the PC. Right-click it and choose **Extract All**. Do not start anything from inside the zip.
2. Connect the radio to the PC with the USB cable and switch the radio on.
3. Open the extracted folder and double-click **flash.bat**. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
4. A list of COM ports comes. Type the number of your radio's port and press Enter.
5. It asks "Does your radio have a BOOT-button": type **n** first and press Enter.
6. Do not remove the cable until it says **Update completed**.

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

## 2. Connect the radio to Wi-Fi

1. On the radio, hold **MODE** for more than 1 second. Choose **Main settings → Connectivity & clock → Configure Wi-Fi**.
2. The radio makes its own Wi-Fi. Its name (**TEF_** and a number) is shown on the screen.
3. Connect your mobile to that Wi-Fi and open `http://192.168.4.1` in the browser.
4. Select your home Wi-Fi, type its password and tap **Save and Connect**.

The Wi-Fi must be **2.4 GHz**; the radio cannot see 5 GHz. It remembers up to 4 networks. Your mobile hotspot also works: add it once in the same way.

## 3. Install the app

Needs Android 8 or newer.

1. The app is **KumarTEFRadio-1.8.apk**, inside the extracted folder. Copy it to your mobile. Or download the same zip on the mobile and extract it in the Files app.
2. Tap the APK and install it. If the mobile asks, allow "unknown sources".
3. Keep the mobile and the radio on the same Wi-Fi.
4. Open the app. It finds the radio by itself, and the light at the top turns green.

If it does not find the radio: open **Settings**, type the address of the radio and tap **Look again**.

## 4. Listen on your mobile

<img src="pics/remote_en.png" width="260" alt="The Remote page of the app">

On the **Remote** page, tap **Listen on this phone**. The sound comes over Wi-Fi and continues when the screen is off.

- FM is in stereo when the radio is set to Stereo.
- MUTE on the radio silences only the radio, not the mobile.
- Tap the big number to type a frequency.
- Only one mobile or PC can listen directly at a time. For more people, use the web server.

## 5. DRM digital radio

<img src="pics/drm_en.png" width="260" alt="The DRM page of the app">

1. Open **DRM** and tap a station. Green text means it is sending DRM with full power now.
2. Choose where you want the sound: on the mobile, on the radio, or both.
3. The sound starts when the SNR is above 11 dB. A long wire antenna outside helps the most.

DRM needs Wi-Fi; the USB cable is not enough. On old 32-bit mobiles DRM is not tested yet.

## 6. Web server in your own Wi-Fi

<img src="pics/server_en.png" width="260" alt="The Web Server settings of the app">

Others can see and hear your radio in a browser. They need no app and no cable.

1. In the app, open **Settings** and switch on **Web Server**. An address and a PIN will come.
2. Tap **Send the address** and share it, for example on WhatsApp.
3. People on the same Wi-Fi open it in Chrome, Edge or Firefox. Up to 15 can listen at a time.
4. Everybody can look and listen. Only a person who has the PIN can change the station.

The app must keep running on the mobile. If it stops when the screen is off, open the mobile's **Settings → Battery → Kumar TEF Radio → No restrictions**.

## 7. Your radio for the whole world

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

## 8. If something does not work

| What you see | What to do |
|---|---|
| The app keeps looking for the radio | Close the menu on the radio. Check that both are on the same Wi-Fi, not a guest Wi-Fi. |
| "This radio needs the new software (3.4) for that" | Install the firmware in the radio (part 1). |
| "Another phone or computer listens to this radio now" | Stop that one, or use the web server. |
| Sound comes with gaps | Keep the radio nearer to the router. |
| FM is not in stereo | Tap Mono / Stereo on the Remote page. The signal must be strong enough. |
| "the XDR key is wrong" on the Web page | Type the XDRGTK password of your radio. It is `password` until you change it. |

## 9. Go back to the original firmware

Do not worry, you can always install again over USB. Download the official version from [PE5PVB's page](https://github.com/PE5PVB/TEF6686_ESP32/releases), install it in the same way, and choose **3 (Other models)**.

## For a PC or another web server

- Sound: `http://<address of the radio>:8000/` (WAV, 48 kHz stereo) or `rtsp://<address of the radio>:8000/`
- Control: XDRGTK protocol, port 7373. The password is `password` until you change it on the Wi-Fi page of the radio.
- On the radio: **Main settings → Audio settings → Audio output = Wi-Fi** (already set from the start).

## What is tested

The app, DRM and the web server were tested with a TEF6687 radio. With a TEF6686 they are not fully tested yet. If you have one, please try and tell me.

## Thanks and licence

- Firmware: Sjef Verhoeven (PE5PVB) and team. Sound over Wi-Fi: superbar13 (SuperOmega). GPL v3, see [LICENSE](LICENSE).
- Web page: FM-DX Webserver by NoobishSVK and contributors (GPL v3), Node.js, frp, LAME.
- DRM decoder: Dream (GPL v2), Fraunhofer FDK AAC, FFTW, Speex.
- Station list: FMDX.org / FMLIST. Towns: GeoNames (CC BY 4.0). Font: Montserrat (OFL).

All licences are in LICENSES.txt inside the zip. For programmers: the source with all changes is KumarTEF-3.4-source.zip on the [release page](https://github.com/zuhumar/KUMAR-TEF-RADIO/releases/tag/v3.4).

This software is free and comes without any warranty.
