# Pixel 9a: Smart Text Selection treats Romanized Bengali (Banglish) as a street address

**Reporter:** Rahul Halder · **First documented:** 2026-12-17  
**Filed with Google:** [Issue 597750451](https://issuetracker.google.com/issues/597750451) (Android Public Tracker › Text)

## Summary

On a Pixel 9a, selecting the Romanized Bengali phrase `2024 e suru hoeche` ("it started in 2024")
underlines it and offers **"Open in map"**, as if it were a street address. It isn't one.

This happens in WhatsApp, Google Keep and the browser. The same text on a Realme X7 Max gets
normal selection with no map action. So the behavior comes from Pixel/Google system software,
not from the app.

**Type:** usability / false-positive bug. **Not a security issue.** The action only opens a
Maps query that the user has to tap.

![Open in map offered for "2024 e suru hoeche"](screenshots/03-open-in-map-redacted.png)

*(Unrelated chat content in this screenshot has been blurred for privacy.)*

## Environment

| Field | Value |
|---|---|
| Device | Pixel 9a (`tegu`) |
| Build fingerprint | `google/tegu/tegu:17/CP3A.261005.005/16271449:user/release-keys` |
| Android | 17 (API 37), build `CP3A.261005.005` |
| Android System Intelligence | `C.10.playstore.pixel9.1033435992` (versionCode `17013154`) |
| Bound text classifier | `com.google.android.as/com.google.android.apps.miphone.aiai.textclassifier.service.QAiaiTextClassifierService` |

## Findings

**Component.** `adb shell dumpsys textclassification` shows that the bound classifier is
Android System Intelligence (`QAiaiTextClassifierService`). The AOSP default
(`com.google.android.ext.services`) is installed but not bound.

**Likely cause.** `adb shell cmd device_config list textclassifier` lists on-device annotator
models for 21 locales:
`ar da de en es fr it ja ko nb nl nn no pl pt ru sv th tr zh universal`.
**There is no Bengali (`bn`) model.** Romanized Bengali therefore falls through to the
English/`universal` annotator (`text_classifier/v904/universal.fb.manifest`). Its address
detector over-matches the shape `[number] [short token] [words]`.

## Test matrix (Pixel 9a)

"Yes" means the text was underlined and the map action was offered.

| Input | Map action? | Note |
|---|---|---|
| `2024 e suru hoeche` | Yes | original |
| `2024 w suru hoeche` | Yes | single letter `w` |
| `2024 a suru hoeche` | Yes | single letter `a` |
| `2024 te suru hoeche` | Yes | two-letter token `te` |
| `500 e kolkata jabo` | Yes | different number and words |
| `2024 E main st` | Yes | real address shape (control) |
| `2024 e suru hoeche ami kolkata te` | Yes | underline covers the whole sentence |
| `2024 e shuru hoyeche` | No | same meaning, different spelling |
| `2024 suru hoeche` | No | no token between the number and the words |
| `2024 ab suru hoeche` | No | two-letter token `ab` |
| `2024 e ami` | No | only one word after the token |
| `2024 e` | No | no words after the token |
| `Started in 2024` | No | English, number at the end |
| `I am going to Kolkata tomorrow` | No | real place and travel intent |

The detector flags a non-place and misses a real place with travel intent. It is matching
surface form, not meaning. The exact rule is **not** isolated (`te` triggers it, `ab` doesn't),
which fits a trained model rather than a regex.

| | |
|---|---|
| ![](screenshots/01-matrix-a.jpg) | ![](screenshots/02-matrix-b.jpg) |

Dotted underlines mark text the classifier picked up as an entity.

## Steps to reproduce

1. On a Pixel 9a (build above), type `2024 e suru hoeche` in any text field or message.
2. Long-press to select it.
3. Observed: the selection grows to the full phrase and "Open in map" is offered.
4. Expected: plain text selection with no map action.

## Limitations

- The A/B test of disabling ASI was inconclusive. `pm disable-user` printed
  `new state: disabled-user`, but `pm list packages -d` did not list the package and its dump
  still showed an `enabled=1` entry. The component identification therefore rests on the binding
  dump, not on a disable test. ASI was re-enabled afterwards.
- Logcat captured no classifier events during reproduction.

## Suggested fix

Add a Bengali annotator model, or lower address confidence for text detected as code-mixed or
Romanized Indic. Or require stronger address signals (a street-type token, a postcode, a city)
before offering a navigation action.

## Raw adb evidence

Terminal captures from the session. The device serial and one unrelated line are blacked out.

**1. Environment and model config** (build fingerprint, ASI version, `device_config` start)
![](screenshots/adb/adb-01-environment.png)

**2. Bound classifier.** `systemTextClassifierPackage=com.google.android.as`; the AOSP default
`com.google.android.ext.services` shows `binding=false`.
![](screenshots/adb/adb-02-textclassification-binding.png)

**3. Annotator models.** `manifest_url_annotator_*` lists 21 locales and no `bn`.
![](screenshots/adb/adb-03-annotator-models-no-bn.png)

**4. Disable attempt and logcat capture** (see Limitations)
![](screenshots/adb/adb-04-disable-test.png)

## Follow-up

[ContextWeave](https://github.com/rahulhalder123-456/contextweave): a selection layer that abstains when unsure, built in response to this bug.

## Commands used

```powershell
adb shell getprop ro.build.fingerprint
adb shell dumpsys package com.google.android.as | Select-String "versionName"
adb shell dumpsys textclassification
adb shell cmd device_config list textclassifier
```
