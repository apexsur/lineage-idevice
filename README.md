# Tuxidroid

Android on iPhones and iPads, beside iOS.

The name is the recipe: **Tux** (Linux) + **i** (iOS devices) + **droid** (Android). The kernel, the
drivers and the installer it builds on come from [Orchard Linux](https://orchardlinux.org/); this
project adds the Android side for each device.

**This is experimental.** Android runs on one device so far, the iPhone 5 (GSM). Don't use it on a
phone whose data you need. Tuxidroid is independent of Orchard Linux, Apple, Google and LineageOS.

## What runs

| Device | System | Works | Doesn't yet |
|---|---|---|---|
| iPhone 5 (GSM), `n41` | LineageOS 19.1 (Android 12L, Go settings) | screen, touch, Wi-Fi, Bluetooth, speaker, cameras, rotation | microphone, calls and SMS, deep sleep; the GPU flickers in animations; mobile data needs work by hand |

[What every other device could do](docs/devices.md) lists the theory for every iPhone, iPad and iPod
touch that Orchard knows. It marks the **good candidates**.

## Install

You need a Mac or Linux computer with Python 3.11 and [Orchard's tool](https://orchardlinux.org/).

1. Install Orchard Linux on the device with `orchard install`. It makes room beside iOS and fetches
   the device's own firmware from Apple.
2. Start it with `orchard launch` and leave the device plugged in.
3. Add Android:

   ```sh
   ./tuxidroid.py install n41
   ```

   This downloads the newest builds, checks them, asks you once and copies them over. It adds two files
   for Android and an entry to start it. iOS, Linux and the partitions stay as they are.
   If your Linux asks for a password, it prints the two commands to finish with.
4. Restart the device into iOS, then start Android:

   ```sh
   ./tuxidroid.py start n41
   ```

The device starts iOS by itself after every restart. A computer starts Android each time.

> **Not tried yet:** this installer has been tested with stand-in files on a computer, not on a phone.
> The Android on the iPhone 5 was put there by hand, with the same images.

## Bring your device

Read [CONTRIBUTING.md](CONTRIBUTING.md) first, then [docs/porting.md](docs/porting.md). You may use an
LLM; [AGENTS.md](AGENTS.md) is written for it. What counts is that a person tried the result on the
device.

## Licence

GPL-2.0-or-later, like Orchard. No Apple file is in this repository or in any release: each device's
firmware comes from Apple during Orchard's install. See [NOTICE](NOTICE).
