# Enable Dark Mode

By default, Phoenix enables Light Mode to help protect against fingerprinting. Depending on your personal preference, you might prefer to use Dark Mode instead.

## UI

You can configure Light/Dark Mode from the UI under the **`Language and Appearance`** section at **`about:preferences#general`**. Simply select the **`Dark`** box under **`Website appearance`** to use Dark Mode.

## about:config

Set the value of **`layout.css.prefers-color-scheme.content-override`** to **`0`**.

## user.js

Add the following to your `user.js` file:

```sh
user_pref("layout.css.prefers-color-scheme.content-override", 0);
```
