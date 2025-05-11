# Spoof your locale

If you are fluent in English, **for additional privacy and protection against fingerprinting**, we would highly recommend spoofing your locale to `en-US`.

## UI

**N/A**

## about:config

* Set the value of **`intl.accept_languages`** to **`en-US, en`**. **Even if this is already the default, still select the box and press `Enter` so it appears highlighted** to ensure that it's always properly applied.

* Remove **`-JSLocale`** from the value of **`privacy.fingerprintingProtection.overrides`**.

For instance, on **Standard** Phoenix installations, you'll want to set this to:

```sh
+AllTargets,-CanvasExtractionBeforeUserInputIsBlocked,-CSSPrefersColorScheme,-FrameRate,-JSDateTimeUTC
```

On **Extended** Phoenix configs, you'll want to set this to:

```sh
+AllTargets,-CanvasExtractionBeforeUserInputIsBlocked,-CSSPrefersColorScheme,-FrameRate
```

* Set the value of **`privacy.spoof_english`** to **`2`**.

## user.js

Add the following to your `user.js` file, replacing **`+AllTargets,-CanvasExtractionBeforeUserInputIsBlocked,-CSSPrefersColorScheme,-FrameRate,-JSDateTimeUTC`** with **`+AllTargets,-CanvasExtractionBeforeUserInputIsBlocked,-CSSPrefersColorScheme,-FrameRate`** if you're using Phoenix **Extended**:

```sh
user_pref("intl.accept_languages", "en-US, en");
user_pref("privacy.fingerprintingProtection.overrides", "+AllTargets,-CanvasExtractionBeforeUserInputIsBlocked,-CSSPrefersColorScheme,-FrameRate,-JSDateTimeUTC");
user_pref("privacy.spoof_english", 2);
```
