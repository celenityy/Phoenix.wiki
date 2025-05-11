# Enable Disk Caching

By default, Phoenix disables disk caching and clears it on exit due to privacy concerns. Depending on your personal preference, you might prefer to re-enable it.

## UI

**N/A**

## about:config

* If you would **only** like to re-enable disk caching, **while still clearing it on exit**: Set the values of **`browser.cache.disk.enable`** & **`browser.cache.disk_cache_ssl`** to **`true`**.

**Otherwise**:

* Set the values of **`browser.cache.disk.enable`** & **`browser.cache.disk_cache_ssl`** to **`true`**.
* Set the values of **`privacy.clearOnShutdown.cache`** & **`privacy.clearOnShutdown_v2.cache`** to **`false`**.

## user.js

Add the following to your `user.js` file if you would **only** like to re-enable disk caching, **while still clearing it on exit**:

```sh
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk_cache_ssl", true);
```

**Otherwise, add the following**:

```sh
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk_cache_ssl", true);
user_pref("privacy.clearOnShutdown.cache", false);
user_pref("privacy.clearOnShutdown_v2.cache", false);
```
