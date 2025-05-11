# Enable Browser Animations

By default, Phoenix disables certain browser animations to improve the performance and responsiveness of the browser. Depending on your personal preference, you might prefer to re-enable them.

## UI

**N/A**

## about:config

* Set the value of **`sidebar.animation.enabled`** to **`true`**.

* Set the values of **`ui.panelAnimations`** & **`ui.swipeAnimationEnabled`** to **`1`**.

* Set the value of **`ui.prefersReducedMotion`** to **`0`**.

## user.js

Add the following to your `user.js` file:

```sh
user_pref("sidebar.animation.enabled", true);
user_pref("ui.panelAnimations", 1);
user_pref("ui.prefersReducedMotion", 0);
user_pref("ui.swipeAnimationEnabled", 1);
```
