# 🔒 Privacy Notice

Privacy Considerations when using Phoenix

**1.** Phoenix does not collect any data of any kind. It is impossible for us to even if we wanted to, due to the nature of this project.

**2.** Phoenix will **never** sell your data or use your data for any kind of tracking/profiling.

**3.** Phoenix will **never** expose your data to 3rd parties without clear user consent unless explicitly outlined here or elsewhere.

## 3rd Parties

### Mozilla

While we fully disable telemetry, studies, crash reports, diagnostics, & any other form of data collection that we can from Firefox, we still rely on Mozilla for infrastructure that provides critical functionality. This functionality may include but is not limited to: 

* **Browser Updates**
* **Browsing, Downloading, & Updating Extensions & Plug-ins**
* **Certificate Revocation Checks**
* **Downloading & Updating Mozilla's blocklist for malicious & unsafe add-ons, plugins, & graphics drivers**
* **Downloading & Updating Mozilla's Tracking Protection database**
* **Signing/Verification of requests**
* **Mozilla's 'Remote Settings' Service**

You can check out [Mozilla's Privacy Policy](https://www.mozilla.org/privacy/firefox/) here to better understand what kind of data is collected by these services & how it is handled. You can also see Mozilla's documentation [here](https://support.mozilla.org/kb/how-stop-firefox-making-automatic-connections) for more info & to learn how you can disable this functionality. **Note that Phoenix neuters or disables most of the functionality outlined in Mozilla's privacy policy & documentation that isn't specified above**

Additionally, while not enabled by default, Phoenix also supports [Firefox Sync](https://www.mozilla.org/firefox/features/sync/). Firefox Sync uses E2EE, meaning Mozilla has no access to any data shared. You can learn more about what data is collected & how it's handled by Mozilla [here](https://www.mozilla.org/privacy/firefox/#sync) & [here](https://www.mozilla.org/privacy/mozilla-accounts/). You can also learn more about Sync's design [here](https://hacks.mozilla.org/2018/11/firefox-sync-privacy/).

### Search

Firefox's default search engine is currently Google. This is **not** the case for Phoenix.

Phoenix's default search engine is [Brave Search](https://search.brave.com/), due its strong focus on privacy, lack of censorship, & independent search index.

See Brave's privacy policy [here](https://search.brave.com/help/privacy-policy) for information on what data they collect & how they handle it.

**Keep in mind that you are always in control - When you first install Phoenix, it will ask you before changing your default search engine to Brave.**

In addition to the search engines Firefox includes by default, Phoenix adds the following for you to choose from:

* DuckDuckGo (HTML) - [Privacy Policy](https://duckduckgo.com/privacy)
* DuckDuckGo (Lite) - [Privacy Policy](https://duckduckgo.com/privacy)
* Ecosia - [Privacy Policy](https://blog.ecosia.org/privacy/)
* Kagi - [Privacy Policy](https://kagi.com/privacy)
* Kagi (HTML) - [Privacy Policy](https://kagi.com/privacy)
* MetaGer - [Privacy Policy](https://metager.org/datenschutz)
* Mojeek - [Privacy Policy](https://www.mojeek.com/about/privacy/)
* Mullvad Leta (Brave Index) - [Privacy Policy](https://mullvad.net/help/privacy-policy)
* Mullvad Leta (Google Index) - [Privacy Policy](https://mullvad.net/help/privacy-policy)
* Qwant - [Privacy Policy](https://about.qwant.com/en/legal/confidentialite/)
* Startpage - [Privacy Policy](https://www.startpage.com/en/privacy-policy/)

Phoenix even gives you the option to use no search engine at all!

It should also be noted that Phoenix fully disables search suggestions, meaning that **the only data sent to your search engine of choice is explicitly what you choose to send it.**

### Google Safe Browsing

By default, Firefox (& Phoenix) make use of Google's Safe Browsing technology to provide real-time protection against malicious domains & downloaded files. You can see [here](https://feeding.cloud.geek.nz/posts/how-safe-browsing-works-in-firefox/) & [here](https://support.mozilla.org/kb/how-does-phishing-and-malware-protection-work) to better understand how this works.  

Out of the box, if Firefox can't identify a file you download, it can send metadata to Google. Phoenix fully disables this functionality, meaning that the only queries you will see to Google for this functionality are simply used for updating the database. **All checks for malicious domains & downloaded files are done locally on device.**

This will expose your IP address to Google, so you should ensure that you are making use of some kind of VPN or proxy, which you should already be doing anyways.

You can see Google's privacy policy [here](https://policies.google.com/privacy).

### Quad9

Phoenix enables DNS over HTTPS (without Fallback), with [Quad9](https://quad9.net/) as the default provider.

DNS over HTTPS provides a substantial improvement to privacy & security, so we believe that it's in the best interest of our users to enable.

Quad9 was chosen as our default provider as they have a strict privacy policy, strong track record, servers world-wide, & are a non-profit protected under Swiss jurisdiction. You can check out their privacy policy for more details [here](https://quad9.net/privacy/policy/).

Additionally, **Quad9 provides real-time protection against malicious domains.** This provides our users with enhanced protection & online safety.

We additionally include the following carefully chosen DNS providers as built-in options to choose from:

* **DNS0** - [Privacy Policy](https://www.dns0.eu/privacy)
* **Mullvad** - [Privacy Policy](https://mullvad.net/help/privacy-policy)
* **AdGuard** - [Privacy Policy](https://adguard.com/privacy.html)
* **Wikimedia** - [Privacy Policy](https://meta.wikimedia.org/wiki/Wikimedia_DNS#Privacy_policy)

You can disable this functionality or change providers from the `DNS over HTTPS` section found at `about:preferences#privacy`.

### Geolocation

Some websites may request access to your geolocation for various functionality. 

**Your geolocation is only shared with websites that you explicitly grant permission to access it**. Phoenix disables Geolocation access to all websites by default *(including those annoying prompts!)*- meaning you are always in control & will explicitly determine who you want to share your location with, when, & even if at all. 

We would generally recommend avoiding granting websites this permission if possible, as it's typically unnecessary & the functionality it provides can be accomplished through other means. If you do need this functionality, we would **highly** recommend you set it to **Always Ask** instead of **Allow**, so that you have fine-grained control of when your location is used & by whom. **Please only grant this permission to websites you trust!**

When you grant a website the location permission, in order to determine your position, Standard installations of Firefox will currently use Microsoft's Location Services on Windows, Apple's Location Services on macOS, & Google's Location Services on Linux & as a fallback for Windows & macOS.

Phoenix takes a different approach:

**We completely disable Microsoft Location Services & Google Location Services functionality**.

Geolocation for Windows & Linux users is currently provided by [BeaconDB](https://beacondb.net/). BeaconDB is a privacy-focused free & open location service, created as the spiritual successor to [Mozilla Location Services](https://wikipedia.org/wiki/Mozilla_Location_Service). It should be noted that this support (as well as BeaconDB itself) is **experimental**. Additionally, as BeaconDB is a new service, it may not have coverage for your area. While this is not ideal, we don't have many options unfortunately due to the closure of MLS. I'm not comfortable exposing the location or any sensitive data about my users to Google or Microsoft... so BeaconDB is better than no support at all. Feel free to submit your own data to improve it! See BeaconDB's privacy policy [here](https://beacondb.net/privacy/). Data sent may include nearby access points, cell towers, & the srength of those signals.

On macOS, by default, if enabled on the system, we use Apple's Location Services for geolocation, with BeaconDB acting as a fallback if Apple's services are unavailable. This provides macOS users with a more reliable & accurate geolocation service, but without compromising their privacy to ex. Google or Microsoft. See Apple's privacy policy [here](https://www.apple.com/legal/privacy/data/en/location-services/) to learn more about what data is shared & how this data is processed. You can also check out [Apple's Whitepaper](https://www.apple.com/privacy/docs/Location_Services_White_Paper_Nov_2019.pdf) for more details on how their Location Services are designed.

### uBlock Origin

Out of the box, Phoenix includes the [uBlock Origin](https://github.com/gorhill/uBlock) browser extension for strong content blocking. See uBlock Origin's privacy policy [here](https://github.com/gorhill/uBlock/wiki/Privacy-policy). By default, assets may be fetched from (but not limited to) the following:

* AdGuard - [Privacy Policy](https://adguard.com/privacy.html)
* Cloudflare - [Privacy Policy](https://www.cloudflare.com/privacypolicy/)
* Codeberg - [Privacy Policy](https://codeberg.org/Codeberg/org/src/branch/main/PrivacyPolicy.md)
* [Fanboy](https://fanboy.co.nz)
* GitHub - [Privacy Policy](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
* GitLab - [Privacy Policy](https://about.gitlab.com/privacy/)
* jsDelivr - [Privacy Policy](https://www.jsdelivr.com/terms/privacy-policy)
* Mozilla - [Privacy Policy](https://www.mozilla.org/privacy)
* Statically - [Privacy Policy](https://statically.io/policies/privacy/)
* [Yoyo Internet Services](https://yoyo.org/)

**No sensitive information is sent to any of these providers besides your IP address!**

Note that all of this applies to any standard installation of uBlock Origin *(besides Codeberg)*.

### Chrome Mask

Out of the box, Phoenix includes the [Chrome Mask](https://github.com/denschub/chrome-mask) browser extension to enhance usability & improve quality of life, as it is developed by a Mozilla employee, & meets our high quality standards.

You can see their privacy policy [here](https://github.com/denschub/chrome-mask/blob/main/Privacy.md) - No sensitive data is collected.

### Misc.

On launch of your browser, as well as a set interval, Phoenix will connect to our domain `phoenix.celenity.dev` (hosted over on [Codeberg](https://codeberg.org/)) in order to check for configuration updates. Additionally, on macOS, Phoenix updates its policies through [our own Homebrew Tap Repository](https://codeberg.org/celenity/Phoenix-Policies-macOS). On Arch Linux, policies are updated through the [AUR](https://aur.archlinux.org/packages/phoenix-policies). On Fedora Linux, policies are updated through [our COPR Repository](https://copr.fedorainfracloud.org/coprs/celenity/phoenix-policies/). On Debian/Ubuntu & derivatives, policies are updated through [our MPR repository](https://mpr.makedeb.org/packages/phoenix-policies).

No sensitive data is shared with Codeberg, Arch Linux, makedeb, or the Fedora Project besides your IP address. See Codeberg's privacy policy [here](https://codeberg.org/Codeberg/org/src/branch/main/PrivacyPolicy.md), Arch's [here](https://terms.archlinux.org/docs/privacy-policy/), makedeb's [here](https://www.makedeb.org/privacy/), & Fedora's [here](https://docs.fedoraproject.org/en-US/legal/privacy/).

To disable this functionality, you may install Phoenix [manually](https://phoenix.celenity.dev/#manual-mode-not-recommended).

Phoenix may additionally connect to various 3rd party OCSP servers for revocation checks when a domain doesn't support CRLite and doesn't enable stapling. No sensitive information is shared in these cases besides your IP address.