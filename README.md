# lineage-idevice

Android (LineageOS) on iPhones and iPads, beside iOS. The kernel, the drivers and the installer it builds
on come from [Orchard Linux](https://orchardlinux.org/); this project adds the Android side for each device.

**This is experimental.** Android runs on one device so far, the iPhone 5 (GSM). Don't use it on a
phone whose data you need. This project is independent of Orchard Linux, Apple, Google and LineageOS.

## What runs

| Device | System | Works | Doesn't yet |
|---|---|---|---|
| iPhone 5 (GSM), `n41` | LineageOS 19.1 (Android 12L, Go settings) | screen, touch, Wi-Fi, Bluetooth, speaker, cameras, rotation, mobile data over 3G | microphone, calls, SMS, deep sleep (with the screen off it stays awake); LTE is untested |

[What every other device could do](docs/devices.md) lists the theory for every iPhone, iPad and iPod
touch that Orchard knows. It marks the **good candidates**.

## Android versions

| Devices | Version | State |
|---|---|---|
| 32-bit: A5 to A6X | LineageOS 19.1 (Android 12L) | runs on the iPhone 5 (GSM) |
| 64-bit: A7 and later | LineageOS 24.0 (Android 17) | chosen, not started: no port and no build yet |

The 64-bit version is one system for two kernels: 4 KB memory pages up to the A8X, 16 KB from the A9 on.

## Install

**There is no download yet.** The first public Android image and the app are being prepared; this is how it
will work. The app's source is in [lineage-idevice-app](https://github.com/apexsur/lineage-idevice-app).

You need a Mac and a device that Orchard can start. The iPhone 5 needs a jailbreak with OpenSSH.

1. Get the app, **Install Android**, from the releases, and open it.
2. Connect the device, unlock it and press **Install**. The app shows what it will erase before it does.
   iOS stays. **Turn on USB debugging** there if the screen is broken or you develop: your computer can then
   see and control Android without a question on the phone.
3. The device restarts into iOS. Unlock it, give it a few minutes, then press **Continue** and **Start**.

The device starts iOS by itself after every restart. The app starts Android each time.

## Bring your device

Read [CONTRIBUTING.md](CONTRIBUTING.md) first, then [docs/porting.md](docs/porting.md). You may use an
LLM; [AGENTS.md](AGENTS.md) is written for it. What counts is that a person tried the result on the
device.

## Licence

GPL-2.0-or-later, like Orchard. No Apple file is in this repository or in any release: each device's
firmware comes from Apple during Orchard's install. See [NOTICE](NOTICE).
