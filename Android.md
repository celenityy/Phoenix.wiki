# 🤖 Android

List of features for Phoenix's **Android** configuration.

**Note that this will not cover features already detailed on the standard `Features` page [here](Features.md). This page is ONLY focused on deviations.**

## Fingerprinting

Phoenix for Android enables a *slightly different* set of protections *([targets](https://searchfox.org/mozilla-central/source/toolkit/components/resistfingerprinting/RFPTargets.inc))* for [FPP](https://support.mozilla.org/kb/firefox-protection-against-fingerprinting#w_suspected-fingerprinters) than Phoenix for desktop. **These differences are as follows:**

- Phoenix for Android **doesn't** block first-party canvas data extraction *(`-CanvasImageExtractionPrompt`)*, due to prompts unfortunately not being supported on Android. **Third parties are still blocked from extracting canvas data, and canvas data is still randomized when extracted.**

Phoenix for Android **additionally**:

- Enables [dynamic rounding of content dimensions](https://bugzilla.mozilla.org/show_bug.cgi?id=1407366) **regardless of configuration**

## Enhancements

* Phoenix for Android includes its own set of granular overrides to unbreak websites with [FPP](https://support.mozilla.org/kb/firefox-protection-against-fingerprinting#w_suspected-fingerprinters) *(via `privacy.fingerprintingProtection.granularOverrides`)* by default.
