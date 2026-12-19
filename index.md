---
title: GhostJack Privacy Policy
---

# GhostJack Privacy Policy


Last updated: 2026-12-19. Applies to GhostJack for Windows and GhostJack for Android, published by ShogunLabs.

This policy describes what the software does today. If a later version changes any of it (for example, adding ads or an online service), this policy is updated before that version is released.

## Summary

- GhostJack has no accounts, no analytics and no crash reporting. The Windows app has no ads.
- The Android app shows ads from Google AdMob: one banner on the Play screen. They are never shown over a stream that is playing. See "Advertising" below.
- Your PC's audio goes from your PC to your paired phone, encrypted, over your own network. ShogunLabs and the ad network never receive it.
- GhostJack never records or saves your audio.
- ShogunLabs receives nothing about you. Google AdMob receives the data described under "Advertising" when the Android app requests an ad.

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
- The Android app does not contact any server run by ShogunLabs. It contacts Google's ad servers to load ads (see "Advertising"). Streaming never uses the internet.
- Two buttons open a web page in your browser when you tap them: the Android power-saving help page (dontkillmyapp.com) and, on Windows, the VB-Audio virtual cable download page (vb-audio.com). Those sites have their own privacy policies. GhostJack sends them nothing.

## Advertising (Android app only)

The Android app uses Google AdMob to show ads: a banner on the Play screen, labelled as an advertisement. The Windows app shows no ads.

- **What AdMob receives:** when an ad is requested, Google's ads SDK on your phone sends your device's advertising ID, IP address, device model and operating system, app name and version, and your approximate location derived from the IP address. Google may use this to choose and measure ads. Google's own policy applies: https://policies.google.com/technologies/ads
- **What it does not receive:** your audio, the names or addresses of your PCs, your pairing keys or your settings.
- **Consent:** where the law requires it (for example the European Economic Area and the United Kingdom), the app shows Google's consent form before any ad is requested. You can change your choice later in Settings, Privacy, Ad privacy choices.
- **Your controls:** you can reset or delete your advertising ID in Android Settings, Privacy, Ads. Uninstalling the app stops all ad requests.
- **Children:** the app is not directed to children under 13 (or the age set by local law).

## Purchases (Android app)

Premium is a one-time purchase. On the web it is sold by Dodo Payments, which acts as our reseller and merchant of record. Dodo collects what it needs for the payment, the receipt and tax (such as your name, email address, country and payment details) under its own privacy policy, and emails you a licence key. GhostJack never sees your card or UPI details.

The app sends your licence key only to our licence service, over an encrypted connection. The service checks it with Dodo when Premium is unlocked and again from time to time. To keep a licence on one phone at a time, the licence service stores the key (encrypted) with a scrambled identifier of the phone that holds it, and the time it last changed. The identifier is made on the phone: on Android 8 and later from Android's per-app ID, on older phones at random. The service stores it only in a further scrambled form, and never sends it to Dodo. The licence key is not included in Android backups.

When you buy, Dodo sends the licence service your country, the amount paid, and whether you asked for update emails. Only if you ticked that box does the licence service also keep your name and email address, to send you updates or offers, and every such email has an unsubscribe link. Otherwise your name and email stay with Dodo, and we look them up there only to answer a support or refund request you send us. To have your purchase record deleted, email us; Dodo keeps its own records as the law requires.

When the app is installed from outside Google Play, it also asks the licence service once each time it opens whether this phone already holds a licence, so a reinstall gets Premium back. That request carries only the scrambled phone identifier.

The licence service runs on Cloudflare, which sees your IP address when the app contacts it. We do not store IP addresses.

The page you return to after paying has no analytics. Your licence key reaches GitHub, which hosts that page, as part of its address.

## Android permissions

| Permission | Why |
|---|---|
| Internet, network state, Wi-Fi state | Connect to your PC on the local network or over USB and notice when Wi-Fi drops or returns. |
| Multicast state, nearby Wi-Fi devices | Find your PC on the local network. The app does not use this to locate you. |
| Foreground service (media playback), wake lock | Keep playing with the screen off. |
| Notifications | Show the "now playing" notification that controls playback. |
| Advertising ID (`AD_ID`, `ACCESS_ADSERVICES_AD_ID`) | Let Google AdMob load and measure ads. |

## Children

ShogunLabs does not collect personal information from anyone, including children. The ad network's data use is described under "Advertising".

## Your choices

ShogunLabs collects nothing, so there is nothing to opt out of there. For ads, use Ad privacy choices in the app or your Android ads settings. To remove everything GhostJack stores, remove the phone in the Windows app and uninstall both apps.

## Changes

Changes to this policy are listed in the history of this page's repository at https://github.com/ShogunLabs/ghostjack-privacy/commits/main.

## This website

This page and the GhostJack download page count visits with Umami, a privacy-focused service. It sets no cookies, stores no personal data and respects Do Not Track. The pairing page used by QR codes has no analytics.

## Contact

Questions: reachoutneerajkumar@gmail.com.

<script defer src="https://cloud.umami.is/script.js" data-website-id="6d27c03c-d605-46df-94a6-1e42cdef79b4" data-do-not-track="true"></script>
