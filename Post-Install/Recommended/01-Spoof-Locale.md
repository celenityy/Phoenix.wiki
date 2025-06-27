# Spoof your locale

If you are fluent in English, **for additional privacy and protection against fingerprinting**, we would highly recommend spoofing your locale to `en-US`.

## UI

**N/A**

## about:config

* Set the value of **`privacy.spoof_english`** to **`2`**.

## user.js

Add the following to your `user.js` file:

```sh
user_pref("privacy.spoof_english", 2);
```
