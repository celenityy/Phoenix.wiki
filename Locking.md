# Locked preferences

The goal of this wiki page is to define a clear criteria for determining when to 'lock' certain preferences and functionality and when not to.

Locking a setting serves the main purpose of preventing a user from easily changing it. Advanced users can still override the desired setting (via means such as creating their own custom config file), though this is not recommended or supported.

This is something I've long struggled with since starting the project. We want to not only preserve, but enhance privacy & security of Firefox - while still preserving & also enhancing the freedom of users to control their browsing experience.

Generally speaking, I believe we should take the following into consideration:

* Is it related to telemetry/data collection? If so, it should be locked.

* Is it fingerprintable? While Phoenix is unable to defeat sophisticated fingerprinting scripts (as explained in `Limitations`), we still want to protect against it where possible. Users may change preferences that simply make them stick out and appear 'unique', without actually providing them any benefits. An example of this is the `geo.enabled` preference. This preference is fingerprintable and not the proper way to disable Geolocation functionality in Firefox (`permissions.default.geo` is the actual pref to control this...). Unsuspecting users may try changing `geo.enabled` due to a perceived privacy benefit, without realizing it's actually making their privacy worse! Therefore, we lock it to `true`. Another example of this is Global Privacy Control. Global Privacy Control can be fingerprintable, due to it being exposed to websites & not on by default. However, Global Privacy Control provides meaningful privacy benefits by offering a legally-enforceable way to opt out of tracking - so we enable and lock it. This allows our users to enjoy these benefits without the concern of sticking out and aiding fingerprinting.

One of the main goals of Phoenix is to **prevent** users from having to dig around and use custom 'override' files like this. Phoenix is supposed to be easy and accessible to use - so where viable, users should be able to change functionality via `about:prefereces` or the `about:config`.
