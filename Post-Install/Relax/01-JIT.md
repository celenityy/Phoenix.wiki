# Enable JavaScript Just-in-time Compilation (JIT)

By default, Phoenix disables JavaScript [Just-in-time Compilation (JIT)](https://microsoftedge.github.io/edgevr/posts/Super-Duper-Secure-Mode/), due to security concerns. This results in a performance loss, which may or may not be noticeable depending on your hardware and configuration. **At the cost of security, depending on your personal preference, you might prefer to re-enable JIT**, though this is **NOT** recommended unless necessary.

## UI

**N/A**

## about:config

* If you would **only** like to re-enable JIT for **extensions**: Set the value of **`javascript.options.jit_trustedprincipals`** to **`true`**.

**Otherwise**:

* Set the values of **`javascript.options.baselinejit`**, **`javascript.options.ion`**, **`javascript.options.jit_trustedprincipals`**, **`javascript.options.jithints`**, **`javascript.options.native_regexp`**, & **`javascript.options.wasm_baselinejit`** to **`true`**.

* Set the value of **`javascript.options.main_process_disable_jit`** to **`false`**.

## user.js

Add the following to your `user.js` file if you would **only** like to re-enable JIT for **extensions**:

```sh
user_pref("javascript.options.jit_trustedprincipals", true);
```

**Otherwise, add the following**:

```sh
user_pref("javascript.options.baselinejit", true);
user_pref("javascript.options.ion", true);
user_pref("javascript.options.jit_trustedprincipals", true);
user_pref("javascript.options.jithints", true);
user_pref("javascript.options.main_process_disable_jit", false);
user_pref("javascript.options.native_regexp", true);
user_pref("javascript.options.wasm_baselinejit", true);
```
