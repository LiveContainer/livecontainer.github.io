---
title: Install LocalDevVPN
sidebar_position: 100
---


# How to Install LocalDevVPN

[LocalDevVPN](https://github.com/jkcoxson/LocalDevVPN) is a VPN app that allows your device to talk to itself, and is essential to on-device app installing, app refreshing, and JIT enabling. Unfortunately, as you've probably heard recently, it was removed from App Store by Apple. This guide will walk you through how to install it on your device.

~~You may directly use 3uFPSync instaed of installing i4Tools, but I still list it as an option.~~

## Preliminary

Thanks to recent [researches into FairPlay](https://github.com/EthanArbuckle/fairplay-decrypt), a way was found to *re-personalize* encrypted apps using public credentials, which allow AppStore-delisted apps like LocalDevVPN to be installed to your device as if it were installed from AppStore.

<details>
<summary>Method 1: 3uFPSync (not working) </summary>
:::warning
3uTools has shutdown their sync server, so the 3uFPSync method won't work at this point.
:::

## Method 1: 3uFPSync

If you are pretty familar with Python development and command line etc. we recommend you to directly use [3uFPSync (developed by Duy Tran)](https://github.com/khanhduytran0/3uFPSync) to install it back to your device.

1. Clone the repo
2. Install Python dependencies:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```
3. Connect your device to your PC/Mac
4. Install LocalDevVPN:
```bash
python run.py
```

Then LocalDevVPN should be installed to your device.
</details>

## Method 2: i4Tools (爱思助手)
:::note
Even though i4Tools and 3uTools are basically the same app, 3uTools can no longer install their store app onto your device, so only i4Tools can be used. Please be informed that i4Tools, like 3uTools, also sends a lot of telemetry data. So use this method if you don't care about that.
:::
1. Open this guide on your device and tap the button below to install the re-personalized LocalDevVPN (i4Tools credential) ipa to your device.
    <p>
    <a href="itms-services://?action=download-manifest&url=https://github.com/LiveContainer/livecontainer.github.io/releases/download/ldvpn/LocalDevVPN_i4.plist" target="_blank"><img src="https://github.com/CelloSerenity/altdirect/blob/main/assets/png/Download_Blue.png?raw=true" alt="Download .ipa" width="200" /></a>
    </p>
    It may take a while before the install confirmation to appear
2. Try to open LocalDevVPN.
3. If LocalDevVPN launches correctly, then congratulations, you can close this guide. Otherwise, please keep following this guide.
4. [Install i4Tools](https://i4.cn/), and follow its instruction to install necessary drivers if needed.
5. Connect your device to your PC/Mac
6. Click "安装移动端" to install their app on your device
    <p class="img-scroll">
    <img src="/img/install-ldvpn/1.jpg" />
    </p>
7. Check if their app (simNote) is installed on your device.
8. Try to open LocalDevVPN again. 
9. LocalDevVPN should launch correctly. You may remove their store app from you device and i4Tool from your PC/Mac afterwards.