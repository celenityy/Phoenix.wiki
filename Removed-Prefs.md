# ⚠️ Removed Preferences

Preferences that were historically included in Phoenix, but no longer are:

___

```sh
lockPref("webchannel.allowObject.urlWhitelist", "");
```

**Why?**

* Removed from Firefox

___

```sh
defaultPref("intl.accept_languages", "en-US, en");
defaultPref("intl.locale.requested", "en-US");
```

**Why?**

* Breaks Firefox Translations, and certain extensions such as TWP
* Also should just leave this to the user tbh
* [https://codeberg.org/celenity/Phoenix/issues/10](https://codeberg.org/celenity/Phoenix/issues/10)

___

```sh
defaultPref("dom.enable_web_task_scheduling", true);  // https://blog.mozilla.org/performance/2022/06/02/prioritized-task-scheduling-api-is-prototyped-in-nightly/
```

**Why?**

* Causes weird issues in some cases, also still experimental
* [https://github.com/yokoffing/Betterfox/issues/355](https://github.com/yokoffing/Betterfox/issues/355)

___

```sh
defaultPref("browser.firefox-view.search.enabled", false);
defaultPref("browser.firefox-view.virtual-list.enabled", false);
defaultPref("browser.tabs.firefox-view-newIcon", false);
defaultPref("browser.tabs.firefox-view-next", false);
```

**Why?**

* Useless Firefox View prefs...

___

```sh
lockPref("browser.newtabpage.activity-stream.feeds.system.topsites", false);
lockPref("browser.newtabpage.activity-stream.feeds.topsites", false);
lockPref("browser.newtabpage.activity-stream.topSitesRows", 0);
lockPref("browser.newtabpage.pinned", "");
lockPref("browser.urlbar.suggest.topsites", false);
```

**Why?**

* These prefs harmless & just have misleading names - actually related to Shortcuts functionality, which is harmless & manually set by users
* We still disable all the sponsored crap & clear Mozilla default sites

___

```sh
lockPref("dom.push.connection.enabled", false);
lockPref("dom.push.serverURL", "");
lockPref("dom.push.userAgentID", "");
```

**Why?**

* Mozilla Push & Web Notifications
* I have yet to see a legitimate use-case for websites using push notifications... but I have very commonly seen it abused for malicious purposes & spam
* [https://mozilla-push-service.readthedocs.io/en/latest/](https://mozilla-push-service.readthedocs.io/en/latest/)
* [https://mozilla-services.github.io/autopush-rs/](https://mozilla-services.github.io/autopush-rs/)
* We still block notifications by default, because I stand my point above - these ARE almost exclusively abused
* But they can occasionally serve legitimate purposes (like chat apps), so if people really want to go out of their way and enable notifs for a specific site... fine
* Push has also previously been required for important security checks [https://github.com/arkenfox/user.js/issues/1811](https://github.com/arkenfox/user.js/issues/1811) which I am definitely not interested in breaking...
* Mozillas push server is also pretty solid from a privacy & security standpoint - E2EE [https://support.mozilla.org/kb/push-notifications-firefox](https://support.mozilla.org/kb/push-notifications-firefox)

___

```sh
lockPref("extensions.getAddons.cache.enabled", false);
```

**Why?**

* Disable fetching AMO Metadata
* [https://support.mozilla.org/kb/how-stop-firefox-making-automatic-connections#w_add-on-metadata-updating](https://support.mozilla.org/kb/how-stop-firefox-making-automatic-connections#w_add-on-metadata-updating)
* Completely harmless - see [https://github.com/arkenfox/user.js/issues/615](https://github.com/arkenfox/user.js/issues/615)

___

```sh
lockPref("browser.search.update", false);
```

**Why?**

* Disable Search Engine Updates
* Completely harmless & likely actually doing harm, updating search engines is useful & does not have any privacy gain

___

```sh
defaultPref("browser.tabs.tabmanager.enabled", false);
defaultPref("services.sync.prefs.sync.browser.tabs.tabmanager.enabled", true);
```

**Why?**

* Disables annoying "tab manager" dropdown always showing - sadly Pref has been removed

___

```sh
lockPref("widget.non-native-theme.enabled", true); // [DEFAULT]
```

**Why?**

* Enforce using standard cross-platform widget theme, pref removed

___

```sh
lockPref("security.app_menu.recordEventTelemetry", false);
lockPref("security.certerrors.recordEventTelemetry", false);
lockPref("security.protectionspopup.recordEventTelemetry", false);
```

**Why?**

* TELEMETRY
* Removed [https://github.com/arkenfox/user.js/issues/1918](https://github.com/arkenfox/user.js/issues/1918)

___

```sh
lockPref("dom.ipc.processHangMonitor", false);
lockPref("dom.ipc.reportProcessHangs", false);
lockPref("hangmonitor.timeout", 0);
```

**Why?**

* Harmless, actually useful to know when a site/plugin is misbehaving...
* [https://searchfox.org/mozilla-release/source/modules/libpref/init/StaticPrefList.yaml#3013](https://searchfox.org/mozilla-release/source/modules/libpref/init/StaticPrefList.yaml#3013)
