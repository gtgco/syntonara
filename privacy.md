---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy for Syntonara

Last updated: 2 December 2026

Syntonara is a musical instrument tuner for Android. This policy explains what the
app does with your data. The short version: it collects nothing, and it has no
ability to send anything anywhere.

## What Syntonara collects

Nothing. Syntonara has no accounts, no analytics, no advertising, no crash
reporting, and no network code of any kind. The app does not request the
`INTERNET` permission, so it is not technically capable of transmitting your data
even by accident.

## Microphone access

Syntonara requests the `RECORD_AUDIO` permission because a tuner has to hear your
instrument to tell you what note it is playing.

Audio from your microphone is analysed on your device, in memory, as it arrives.
Each short slice of sound is converted into a pitch estimate and then discarded.
Audio is never written to storage, never retained after the app closes, and never
transmitted off the device.

The microphone is only active while Syntonara is open and in the foreground. Closing
the app, switching to another app, or locking your screen stops the microphone
immediately.

## What is stored on your device

Syntonara saves your settings so the app opens the way you left it:

- the instrument and tuning you last selected
- whether chromatic mode is on
- your reference pitch calibration (A4, between 415 and 466 Hz)
- your in-tune tolerance in cents
- whether note names are shown as sharps or flats
- whether strings are detected automatically
- whether the screen is kept awake while tuning

These are stored in the app's private storage on your device using Android's
standard preferences mechanism. They are not readable by other apps, and they are
removed when you uninstall Syntonara.

Syntonara opts out of Android's automatic backup, so even these settings are never
copied to a Google account or anywhere else. They exist only on your device. The
trade-off is deliberate: if you move to a new phone, you will pick your instrument
and tuning again.

Syntonara requires no account of any kind. There is no sign-in, no Google account
and no Google Drive involvement at any point.

## The rating prompt

After you have tuned a number of strings, Syntonara may ask once whether you would
like to rate it. That card is drawn by the Google Play Store app, not by Syntonara,
using Android's standard in-app review mechanism. Syntonara learns nothing from it:
it is not told whether you rated, what you rated, or whether the card was even
shown. If your device has no Play Store, nothing happens at all.

To decide when to ask, Syntonara keeps a count of the strings you have brought into
tune and a note of whether it has already asked. Both are stored on your device
alongside your settings and, like them, are never sent anywhere.

## Feedback

The "Send feedback" row in Settings opens your own email app with the support
address filled in. Nothing is sent unless you choose to send it, and it goes
through your email account, not through any system of ours.

## Children

Syntonara contains no ads, no in-app purchases, no social features, and no data
collection, so it is suitable for users of any age.

## Permissions in full

| Permission | Why |
| --- | --- |
| `RECORD_AUDIO` | To hear your instrument and measure its pitch. Audio is processed on-device and immediately discarded. |

Syntonara requests no other permissions.

## Changes to this policy

If a future version of Syntonara ever collects or transmits data, this policy will
be updated before that version is released, and the change will be described in
the release notes.

## Contact

Questions about this policy can be sent to
[noreply-syntonara.app@gtgcollc.com](mailto:noreply-syntonara.app@gtgcollc.com).
