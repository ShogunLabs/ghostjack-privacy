---
title: GhostJack Privacy Policy
---

# GhostJack Privacy Policy

Last updated: 2026-12-18. Applies to GhostJack for Windows and GhostJack for Android, published by ShogunLabs.

This policy describes what the software does today. If a later version changes any of it (for example, adding ads or an online service), this policy is updated before that version is released.

## Summary

- GhostJack has no accounts, no analytics, no advertising and no crash reporting.
- Your PC's audio goes from your PC to your paired phone, encrypted, over your own network. ShogunLabs never receives it.
- GhostJack never records or saves your audio.
- Nothing about you is sent to ShogunLabs or to any third party.

## What GhostJack does with audio

The Windows app captures the sound your PC is playing and sends it to a phone you have paired. The link is encrypted end to end between the two devices (Noise protocol, ChaCha20-Poly1305). The audio is played on the phone and discarded. It is held in memory for a fraction of a second as a playback buffer and is never written to disk, uploaded or retained.

The phone's microphone is not used. The Android app does not request microphone permission.

## What is stored on your devices

On the phone:

- A private key that identifies the phone, encrypted with a key held in the Android Keystore.
- The public keys of PCs you paired with.
- The addresses and names of PCs you connected to recently, so you can reconnect.
- Your settings (sound mode, equalizer, theme, language).

On the PC:

- A private key that identifies the PC, protected with Windows data protection (DPAPI).
- The public keys and names of the phones you paired.
- Your settings.

This data stays on the device. Removing a phone in the Windows app, clearing the Android app's data, or uninstalling either app deletes it.

## Network use

- The apps talk to each other on your local network (Wi-Fi) or over a USB cable. The PC announces itself on the local network so your phone can find it. That announcement contains a random identifier, the PC's name and its ports, and is not sent beyond your network.
- The Android app does not contact any server run by ShogunLabs or anyone else.
- Two buttons open a web page in your browser when you tap them: the Android power-saving help page (dontkillmyapp.com) and, on Windows, the VB-Audio virtual cable download page (vb-audio.com). Those sites have their own privacy policies. GhostJack sends them nothing.

## Android permissions

| Permission | Why |
|---|---|
| Internet, network state, Wi-Fi state | Connect to your PC on the local network or over USB and notice when Wi-Fi drops or returns. |
| Multicast state, nearby Wi-Fi devices | Find your PC on the local network. The app does not use this to locate you. |
| Foreground service (media playback), wake lock | Keep playing with the screen off. |
| Notifications | Show the "now playing" notification that controls playback. |

## Children

GhostJack does not collect personal information from anyone, including children.

## Your choices

There is nothing to opt out of, because nothing is collected. To remove everything GhostJack stores, remove the phone in the Windows app and uninstall both apps.

## Changes

Changes to this policy are listed in the history of this page's repository at https://github.com/ShogunLabs/ghostjack-privacy/commits/main.

## Contact

Questions: reachoutneerajkumar@gmail.com.
