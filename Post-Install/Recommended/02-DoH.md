# Configure DNS over HTTPS

By default, Phoenix enables DNS over HTTPS *(without fallback)* via Quad9. Depending on your personal preference, you might wish to change resolvers or prefer to disable DNS over HTTPS entirely.

## UI

You can configure DNS over HTTPS from the UI under the **`DNS over HTTPS`** section at **`about:preferences#privacy`**.

**To change providers**: select the box under **`Choose provider:`** to either choose one of our presets/built-in providers, **or** you can add your own by selecting the **`Custom`** option.

**To disable DNS over HTTPS entirely**: select **`Off`** at the bottom.

## about:config

**To change providers**: set the values of **`network.trr.uri`** to the URL of your preferred provider.

Example: `https://dns.quad9.net/dns-query`.

**To use your system's DNS resolver instead** *and only use DoH if supported by your resolver)*: set the value of **`network.trr.mode`** to **`0`**.

## user.js

**To change providers**: Add the following to your `user.js` file, **replacing `https://dns.quad9.net/dns-query` with the URL of your preferred provider**:

```sh
user_pref("network.trr.uri", "https://dns.quad9.net/dns-query");
```

**To use your system's DNS resolver instead** *and only use DoH if supported by your resolver)*: Add the following to your `user.js` file:

```sh
user_pref("network.trr.mode", 0);
```

## Bootstrap

By default, Firefox uses your system's DNS resolver to resolve the address of your configured DNS over HTTPS server. With the following preference, you can bypass your system's DNS resolver entirely. **Note that the value of this preference MUST match your currently configured DNS over HTTPS provider** - this is why we don't set this by default.

### UI

**N/A**

### about:config

Set the value of **`network.trr.bootstrapAddr`** to the **IPv4** address of your currently configured DNS over HTTPS provider.

Example *(for Quad9)*: `9.9.9.9`.

### user.js

Add the following to your `user.js` file, **replacing `9.9.9.9` with the IPv4 address of your currently configured DNS over HTTPS provider**:

```sh
user_pref("network.trr.bootstrapAddr", "9.9.9.9");
```
