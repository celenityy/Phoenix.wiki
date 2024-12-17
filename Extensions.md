# ➕ Extensions

Out of the box, Firefox allows users to install any extension or theme, as long as it is signed by Mozilla. Mozilla also includes a constantly updated built-in Blocklist to take care of malicious or vulnerable extensions.

This is a significantly better approach than any other browser out there takes, and we applaud Mozilla for their efforts.

It is however not perfect - Malicious, shady, or otherwise undesirable extensions are able to fall through the cracks.

[Brace](https://codeberg.org/divested/brace) (a Firefox hardening project similar to Phoenix), developed by Divested Computing Group, decided to handle this by blocking all extensions besides uBlock Origin, NoScript, & enhanced-h264ify, as well as blocking all themes & other types available.

Phoenix disagrees with this approach - **We believe that extensions are important & can provide legitimate benefits to end users.** Mozilla also takes a very nice approach at protecting users unlike nearly every other browser out there (via their signing mechanism as described above). We don't think it's in the best interest of users to simply block all extensions.

Instead Phoenix has opted to do the following:

* We enforce that all extensions must be signed & whitelisted by Mozilla before it can be installed. We also block weak signature algorithms.
* We only allow installing extensions from the AMO, heavily reducing attack surface & preventing any site from being able to install extensions. *(See below for info where exceptions apply)*
* We include our own Blocklist on top of Mozilla's including sketchy/untrustworthy/malicious extensions & themes. When an extension on our blocklist is found, it is immediately disabled & fully uninstalled. If you attempt to install the extension, you will receieve a pop-up explaining why it is blocked. You can see more info on this below.
* Enforce that users are **always** warned before installing an extension, regardless of source.

While this approach is not perfect - we feel it is currently the best option. It strikes a balance between allowing users freedom to install & use extensions - while still significantly improving security & the situation of installing them out of the box.

In the future, we will likely consider running our own installation store - only time will tell & we will have to figure out the best approach if we go that route.

## Installation Sources

**While we only recommend & encourage users to install extensions from the AMO**, we do allow installing certain extensions directly from the developer outside of the AMO. The extensions are still signed by Mozilla to meet their privacy & security standards. We feel this is necessary to [circumvent censorship in regions where extensions may be blocked or unavailable in the AMO](https://yro.slashdot.org/story/24/06/13/0333251/firefox-browser-blocks-anti-censorship-add-ons-at-russias-request) (or if the AMO itself is unavailable), and it allows for use cases like beta/dev testing. Also valuable for cases where an extension may simply not be available in the AMO at all, period.

These extensions are carefully considered. If you would like an extension to be added, it must:

* Be Signed by Mozilla
* Be Free and Open Source
* Provide legitimate value to end-users
* Must never sell data or track users in any way. Any data shared to 3rd parties must be done so for legitimate reasons & with user consent. Anonymous telemetry/analytics are acceptable, although not preferred, and there **must** be a way for the user to opt out of if present.
* Have a solid upstanding & reputation
* Extensions [recommended by Mozilla](https://support.mozilla.org/kb/add-on-badges#w_recommended-extensions) are preferred

**It must be understood that an extension being listed here is not an endorsement or recommendation of any kind. We do not personally vet these *(though Mozilla does through signing...)*. They are simply added as they meet the above criteria, and we recognize the value they provide to users. YOU SHOULD ALWAYS GET YOUR EXTENSIONS FROM THE AMO IF POSSIBLE *(which most of these are also available in!)*.**

We currently allow installing the following from **outside** the AMO & directly from the developer:

* ⭐ [AdGuard AdBlocker](https://github.com/AdguardTeam/AdguardBrowserExtension) - GPLv3
* [Bypass Paywalls Clean](https://gitflic.ru/project/magnolia1234/bypass-paywalls-firefox-clean) - MIT
* ⭐ [Dark Reader](https://github.com/darkreader/darkreader) - MIT
* [FastForward](https://github.com/FastForwardTeam/FastForward) - Unlicense
* [FMHY SafeGuard](https://github.com/fmhy/FMHY-SafeGuard) - GPLv3
* [I still don't care about cookies](https://github.com/OhMyGuus/I-Still-Dont-Care-About-Cookies) - GPLv3
* [Mullvad Browser Extension](https://mullvad.net/browser/extension) - GPLv3
* ⭐ [Privacy Badger](https://privacybadger.org/) - GPLv3
* ⭐ [Query AMO Addon ID](https://github.com/mkaply/queryamoid)
* [Runet Censorship Bypass](https://github.com/anticensority/runet-censorship-bypass) - GPLv3
* ⭐ [SponsorBlock](https://github.com/ajayyy/SponsorBlock) - GPLv3
* ⭐ [uBlock Origin](https://github.com/gorhill/uBlock) - GPLv3
* [Violentmonkey](https://github.com/violentmonkey/violentmonkey) - MIT

* Entries with a star are [recommended by Mozilla](https://support.mozilla.org/kb/add-on-badges#w_recommended-extensions) *(Or in the case of Query AMO Addon ID, developed by a Mozilla employee)*.

Please reach out and/or file an issue if you believe any of these entries should be removed, or if you feel an extension should be added that meets the above criteria.

## Blocklist

We may block an extension or theme for any of the following reasons:

* Privacy invasive/known to track users or otherwise abuse their data
* Search hijacking
* Deceives users
* Scams/Phishing
* Malicious
* Provides monitoring
* Provides no value (Typically where an extension only provides basic functionality that is already supported in the browser, ex. extensions for search engines)
* Otherwise has a sketchy/worrying reputation

See [here](https://codeberg.org/celenity/Phoenix/src/branch/main/policies/Blocklist/blocklist.json) for specific reasons on why an extension may be blocked.

Our blocklist currently includes the following:

* ⚠️ [360 Internet Protection](https://addons.mozilla.org/firefox/addon/360-internet-protection/)
* ⚠️ [AdBlock for Firefox](https://addons.mozilla.org/firefox/addon/adblock-for-firefox/)
* ⚠️ [Adblock Plus](https://addons.mozilla.org/firefox/addon/adblock-plus/)
* ⚠️ [Adblock_S](https://addons.mozilla.org/firefox/addon/voidblock/)
* ⚠️ [AdBlocker Lite](https://addons.mozilla.org/firefox/addon/adblocker-lite-firefox/)
* ⚠️ [AdBlocker Ultimate](https://addons.mozilla.org/firefox/addon/adblocker-ultimate/)
* ⚠️ [Add Brave Search](https://addons.mozilla.org/firefox/addon/add-brave-search/)
* ⚠️ [Add custom search engine](https://addons.mozilla.org/firefox/addon/add-custom-search-engine/)
* ⚠️ [Amazon Assistant for Firefox](https://addons.mozilla.org/firefox/addon/amazon-browser-bar/)
* ⚠️ [Avast Online Security & Privacy](https://addons.mozilla.org/firefox/addon/avast-online-security/)
* ⚠️ [Avast SecureLine VPN](https://addons.mozilla.org/firefox/addon/avast-secureline-vpn/)
* ⚠️ [Avast SafePrice](https://addons.mozilla.org/firefox/addon/avast-safeprice/)
* ⚠️ [AVG Online Security](https://addons.mozilla.org/firefox/addon/avg-online-security/)
* ⚠️ [Blend In and Spoof Everything](https://addons.mozilla.org/firefox/addon/blend-in-and-spoof-everything/)
* ⚠️ [BMC TrueSight Real User Monitoring Enterprise](https://addons.mozilla.org/firefox/addon/bmc-truesight-eue-enterprise/)
* ⚠️ [BP Block Font Fingerprint](https://addons.mozilla.org/firefox/addon/bp-block-font-fingerprint/)
* ⚠️ [Brave search](https://addons.mozilla.org/firefox/addon/brave-search/)
* ⚠️ [Browser Plugs Spoof FP Random](https://addons.mozilla.org/firefox/addon/browser-plugs-spoof-fp-random/)
* ⚠️ [Canvas Blocker - Fingerprint Protect](https://addons.mozilla.org/firefox/addon/canvas-blocker-no-fingerprint/)
* ⚠️ [CanvasBlocker](https://addons.mozilla.org/firefox/addon/canvasblocker/)
* ⚠️ [Converter Suite & Custom Web Search](https://addons.mozilla.org/firefox/addon/convertersuitecustomwebsearch/)
* ⚠️ [Custom Search Tool](https://addons.mozilla.org/firefox/addon/custom-search-tool/)
* ⚠️ [CyberGhost Cookie Cleaner](https://addons.mozilla.org/firefox/addon/cyberghost-cookie-cleaner/)
* ⚠️ [CyberGhost VPN Free Proxy](https://addons.mozilla.org/firefox/addon/cyberghost-vpn-free-proxy/)
* ⚠️ [Decentraleyes](https://addons.mozilla.org/firefox/addon/decentraleyes/)
* ⚠️ [Document Converter & Search](https://addons.mozilla.org/firefox/addon/document-converter-search/)
* ⚠️ [Earth View 360° & Custom Web Search](https://addons.mozilla.org/firefox/addon/earth-view-360-custom-search/)
* ⚠️ [Easy Games Tab & Custom Web Search](https://addons.mozilla.org/firefox/addon/easygamestabcustomwebsearch/)
* ⚠️ [Easy Manuals Finder & Custom Web Search](https://addons.mozilla.org/firefox/addon/easymanualscustom-web-search/)
* ⚠️ [Easy Print](https://addons.mozilla.org/firefox/addon/easy-print2/)
* ⚠️ [eBook Search](https://addons.mozilla.org/firefox/addon/ebook-search/)
* ⚠️ [Ecosia — The search engine that plants trees](https://addons.mozilla.org/firefox/addon/ecosia-the-green-search/)
* ⚠️ [Eno® from Capital One®](https://addons.mozilla.org/firefox/addon/capital-one-eno/)
* ⚠️ [ExpressVPN](https://addons.mozilla.org/firefox/addon/expressvpn/)
* ⚠️ [Ezy Alarm Clock & Custom Web Search](https://addons.mozilla.org/firefox/addon/ezy-alarmclock-customwebsearch/)
* ⚠️ [Ezy Photo Tab & Custom Web Search](https://addons.mozilla.org/firefox/addon/ezyphototabcustomwebsearch/)
* ⚠️ [Ezy Screenshot & Custom Web Search](https://addons.mozilla.org/firefox/addon/ezyscreenshotcustom-web-search/)
* ⚠️ [Ezy Speed Test & Custom Web Search](https://addons.mozilla.org/firefox/addon/ezy-speed-test-customwebsearch/)
* ⚠️ [Facebook Container](https://addons.mozilla.org/firefox/addon/facebook-container/)
* ⚠️ [Facebook Container - Expanded](https://addons.mozilla.org/firefox/addon/facebook-container-newalexndra/)
* ⚠️ [FakeBux for Roblox](https://addons.mozilla.org/firefox/addon/fakebux-for-roblox/)
* ⚠️ [Fakespot](https://addons.mozilla.org/firefox/addon/fakespot-fake-reviews-amazon/)
* ⚠️ [Fingerprint shelter](https://addons.mozilla.org/firefox/addon/fingerprintns/)
* ⚠️ [Fingerprint Shield](https://addons.mozilla.org/firefox/addon/fingerprint-shield/)
* ⚠️ [Fingerprint Spoof](https://addons.mozilla.org/firefox/addon/fingerprint-spoof/)
* ⚠️ [Firefox Translations](https://addons.mozilla.org/firefox/addon/firefox-translations/)
* ⚠️ [Flash Block (Plus)](https://addons.mozilla.org/firefox/addon/noflash/)
* ⚠️ [Flash Video Player for Facebook](https://addons.mozilla.org/firefox/addon/facebook-flash-video-player/)
* ⚠️ [Flight Tab Pro & Custom Web Search](https://addons.mozilla.org/firefox/addon/flighttabprocustomwebsearch/)
* ⚠️ [Free VPN & Adblock - 1VPN](https://addons.mozilla.org/firefox/addon/1vpn/)
* ⚠️ [Freespoke Search](https://addons.mozilla.org/firefox/addon/freespoke-search/)
* ⚠️ [Font Fingerprint Defender](https://addons.mozilla.org/firefox/addon/font-fingerprint-defender/)
* ⚠️ [Ghostery - Privacy Ad Blocker](https://addons.mozilla.org/firefox/addon/ghostery/)
* ⚠️ [Ghostery Private Search for Firefox](https://addons.mozilla.org/firefox/addon/ghostery-private-search/)
* ⚠️ [Glider Proctoring](https://addons.mozilla.org/firefox/addon/glider-proctoring/)
* ⚠️ [GLIDER.ai Proctoring](https://addons.mozilla.org/firefox/addon/glider-ai-proctoring/)
* ⚠️ [Google Analytics Opt-out](https://addons.mozilla.org/firefox/addon/google-analytics-opt-out/)
* ⚠️ [Google Analytics Opt-Out](https://addons.mozilla.org/firefox/addon/google-analytics-optout/)
* ⚠️ [Google Container](https://addons.mozilla.org/firefox/addon/google-container/)
* ⚠️ [Google Container - with Integrations](https://addons.mozilla.org/firefox/addon/google-contain-integrations/)
* ⚠️ [Google Container Minus YouTube](https://addons.mozilla.org/firefox/addon/google-container-minus-youtube/)
* ⚠️ [Google Container Minus YouTube & Search Pages](https://addons.mozilla.org/firefox/addon/google-container-minus-yt-srch/)
* ⚠️ [Google Tag Manager Blocker](https://addons.mozilla.org/firefox/addon/google-tag-manager-blocker/)
* ⚠️ [Grammarly](https://addons.mozilla.org/firefox/addon/grammarly-1/)
* ⚠️ [Ground News Bias Checker](https://addons.mozilla.org/firefox/addon/ground-news-bias-checker/)
* ⚠️ [HealthGuard](https://addons.mozilla.org/firefox/addon/healthguard/)
* ⚠️ [Honey](https://addons.mozilla.org/firefox/addon/honey/)
* ⚠️ [HTTP to HTTPS](https://addons.mozilla.org/firefox/addon/http-to-https/)
* ⚠️ [HTTPS by default](https://addons.mozilla.org/firefox/addon/https-by-default/)
* ⚠️ [HTTPS Everywhere](https://www.eff.org/https-everywhere)
* ⚠️ [I don't care about cookies](https://addons.mozilla.org/firefox/addon/i-dont-care-about-cookies/)
* ⚠️ [Irobux](https://addons.mozilla.org/firefox/addon/irobux/)
* ⚠️ [JShelter](https://addons.mozilla.org/firefox/addon/javascript-restrictor/)
* ⚠️ [Just Search Qwant](https://addons.mozilla.org/firefox/addon/just-search-qwant/)
* ⚠️ [LastPass Password Manager](https://addons.mozilla.org/firefox/addon/lastpass-password-manager/)
* ⚠️ [Logify - Parental Control](https://addons.mozilla.org/firefox/addon/logify-parental-control/)
* ⚠️ [Map Route Pro and Search](https://addons.mozilla.org/firefox/addon/map-route-pro-and-search/)
* ⚠️ [Maps & Driving Directions](https://addons.mozilla.org/firefox/addon/maps-driving-directions2/)
* ⚠️ [Maps Assist & Custom Web Search](https://addons.mozilla.org/firefox/addon/mapsassistcustomwebsearch/)
* ⚠️ [Maps Driving Directions](https://addons.mozilla.org/firefox/addon/maps-driving-directions/)
* ⚠️ [Microsoft Bing Homepage](https://addons.mozilla.org/firefox/addon/binghomepage/)
* ⚠️ [Microsoft Bing Homepage and Search Engine](https://addons.mozilla.org/firefox/addon/bing-homepage-searchengine/)
* ⚠️ [Microsoft Bing Search Engine](https://addons.mozilla.org/firefox/addon/bing-search-engine-/)
* ⚠️ [MIP Fingerprint](https://addons.mozilla.org/firefox/addon/mipfingerprintcommunicator/)
* ⚠️ [MSN Homepage and Bing Search Engine](https://addons.mozilla.org/firefox/addon/msn-homepage-bing-searchengine/)
* ⚠️ [MSN Homepage, New Tab and Bing Search Engine](https://addons.mozilla.org/firefox/addon/msn-dhp-ntp-bing-dse/)
* ⚠️ [Movie Search](https://addons.mozilla.org/firefox/addon/movie-search/)
* ⚠️ [Music Search](https://addons.mozilla.org/firefox/addon/music-search/)
* ⚠️ [Netzilo Secure Browser](https://addons.mozilla.org/firefox/addon/netzilo-secure-browser/)
* ⚠️ [New Tab by Yahoo](https://addons.mozilla.org/firefox/addon/new-tab-by-yahoo/)
* ⚠️ [NewsGuard](https://addons.mozilla.org/firefox/addon/newsguard/)
* ⚠️ [No Fingerprint](https://addons.mozilla.org/firefox/addon/no-fingerprint/)
* ⚠️ [NordPass](https://addons.mozilla.org/firefox/addon/nordpass-password-management/)
* ⚠️ [NordPass (desktop app version )](https://addons.mozilla.org/firefox/addon/nordpass-password-manager/)
* ⚠️ [NordVPN](https://addons.mozilla.org/firefox/addon/nordvpn-proxy-extension/)
* ⚠️ [Norton Family](https://addons.mozilla.org/firefox/addon/nortonfamily/)
* ⚠️ [Norton Password Manager](https://addons.mozilla.org/firefox/addon/norton-password-manager/)
* ⚠️ [Norton Safe Web](https://addons.mozilla.org/firefox/addon/norton-safe-web/)
* ⚠️ [OneSearch](https://addons.mozilla.org/firefox/addon/onesearch/)
* ⚠️ [Package Tracking Tab & Custom Web Search](https://addons.mozilla.org/firefox/addon/packagetrackingtabcustomsearch/)
* ⚠️ [Presearch.com Search Extension](https://addons.mozilla.org/firefox/addon/presearch-org-search-extension/)
* ⚠️ [Private Internet Access](https://addons.mozilla.org/firefox/addon/private-internet-access-ext/)
* ⚠️ [Quick Live News & Custom Web Search](https://addons.mozilla.org/firefox/addon/quicklivenewscustomwebsearch/)
* ⚠️ [Quick Recipe Hub & Custom Web Search](https://addons.mozilla.org/firefox/addon/quickrecipehubcustomwebsearch/)
* ⚠️ [Qwant - Search engine](https://addons.mozilla.org/firefox/addon/qwant-the-search-engine/)
* ⚠️ [Qwant for you](https://addons.mozilla.org/firefox/addon/qwant-for-you/)
* ⚠️ [Qwant VIPrivacy](https://addons.mozilla.org/firefox/addon/qwantcom-for-firefox/)
* ⚠️ [Robux Changer](https://addons.mozilla.org/firefox/addon/robux-changer/)
* ⚠️ [Safe Search Powered by Yahoo](https://addons.mozilla.org/firefox/addon/safe-search-powered-by-yahoo/)
* ⚠️ [Safeplex Search](https://addons.mozilla.org/firefox/addon/safeplex-search/)
* ⚠️ [Search and New Tab by Yahoo](https://addons.mozilla.org/firefox/addon/search-and-new-tab-by-yahoo/)
* ⚠️ [Search and Wider Mail by Yahoo](https://addons.mozilla.org/firefox/addon/yahoo-wider-mail/)
* ⚠️ [Search Smart](https://addons.mozilla.org/firefox/addon/search-smart/)
* ⚠️ [search-fastshare.cz](https://addons.mozilla.org/firefox/addon/search-fastshare-cz/)
* ⚠️ [search-gearslutz](https://addons.mozilla.org/firefox/addon/search-gearslutz)
* ⚠️ [search-kytary.cz](https://addons.mozilla.org/firefox/addon/search-kytary-cz)
* ⚠️ [search-odysee.com](https://addons.mozilla.org/firefox/addon/search-odysee-com/)
* ⚠️ [search-searx](https://addons.mozilla.org/firefox/addon/search-searx/)
* ⚠️ [search-thomann--cz](https://addons.mozilla.org/firefox/addon/search-thomann--cz/)
* ⚠️ [search-thomann--intl](https://addons.mozilla.org/firefox/addon/search-thomann--intl/)
* ⚠️ [SignalHire](https://addons.mozilla.org/firefox/addon/signalhire-best-contact-finder/)
* ⚠️ [SingleFile Auto-Save](https://addons.mozilla.org/firefox/addon/single-file-auto-save/)
* ⚠️ [Smart HTTPS](https://addons.mozilla.org/firefox/addon/smart-https-revived/)
* ⚠️ [Speed Test Meter and Search](https://addons.mozilla.org/firefox/addon/speed-test-meter-and-search/)
* ⚠️ [Sponsored Search by FreeTestNow](https://addons.mozilla.org/firefox/addon/ep-freetestnow/)
* ⚠️ [Sponsored Search by SearchesCentral](https://addons.mozilla.org/firefox/addon/searches-central-tab/)
* ⚠️ [Sport Search](https://addons.mozilla.org/firefox/addon/sport-search/)
* ⚠️ [Startpage](https://addons.mozilla.org/firefox/addon/startpage-private-search/)
* ⚠️ [Startpage search](https://addons.mozilla.org/firefox/addon/startpage-search/)
* ⚠️ [Stay secure with CyberGhost VPN Free Proxy](https://addons.mozilla.org/firefox/addon/stay-secure-with-cyberghost/)
* ⚠️ [Surfshark VPN Extension](https://addons.mozilla.org/firefox/addon/surfshark-vpn-proxy/)
* ⚠️ [Swisscows](https://addons.mozilla.org/firefox/addon/swisscows-search/)
* ⚠️ [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
* ⚠️ [Task Manager Tab & Custom Web Search](https://addons.mozilla.org/firefox/addon/task-manager-custom-web-search/)
* ⚠️ [Trace](https://addons.mozilla.org/firefox/addon/absolutedouble-trace/)
* ⚠️ [Trending News & Search](https://addons.mozilla.org/firefox/addon/trending-news-search/)
* ⚠️ [Turbo Converter & Custom Web Search](https://addons.mozilla.org/firefox/addon/turboconverter-customwebsearch/)
* ⚠️ [Twitter Container](https://addons.mozilla.org/firefox/addon/twitter-container/)
* ⚠️ [Twitter/X Container](https://addons.mozilla.org/firefox/addon/twitter-x-container/)
* ⚠️ [vidIQ Vision for YouTube](https://addons.mozilla.org/firefox/addon/vidiq-vision-youtube/)
* ⚠️ [View Manuals & Custom Web Search](https://addons.mozilla.org/firefox/addon/view-manuals-custom-web-search/)
* ⚠️ [View PDF](https://addons.mozilla.org/firefox/addon/view-pdf/)
* ⚠️ [View Recipes & Custom Web Search](https://addons.mozilla.org/firefox/addon/view-recipes-custom-web-search/)
* ⚠️ [Weather Authority & Custom Web Search](https://addons.mozilla.org/firefox/addon/weatherauthoritycustomsearch/)
* ⚠️ [Web Threat Shield](https://addons.mozilla.org/firefox/addon/web-threat-shield/)
* ⚠️ [WebGL Fingerprint Defender](https://addons.mozilla.org/firefox/addon/webgl-fingerprint-defender/)
* ⚠️ [Webroot Antivirus](https://addons.mozilla.org/firefox/addon/webroot-antivirus/)
* ⚠️ [Webroot Safe](https://addons.mozilla.org/firefox/addon/webroot-safe-webrootsafe-me/)
* ⚠️ [Webroot Setup](https://addons.mozilla.org/firefox/addon/webroot-setup/)
* ⚠️ [Webroot.com/safe](https://addons.mozilla.org/firefox/addon/webroot-com-safe/)
* ⚠️ [Yahoo jp](https://addons.mozilla.org/firefox/addon/yahoo-jp/)
* ⚠️ [Yahoo New Tab](https://addons.mozilla.org/firefox/addon/yahoo-new-tab/)
* ⚠️ [Yahoo Search Addon](https://addons.mozilla.org/firefox/addon/yahoo-search-addon/)
* ⚠️ [Yahoo Toolbar and New Tab](https://addons.mozilla.org/firefox/addon/yahoo-toolbar-and-new-tab/)
* ⚠️ [Yahoo! Search](https://addons.mozilla.org/firefox/addon/yahoo-search/)
* ⚠️ [Yandex Elements: Weather](https://addons.mozilla.org/firefox/addon/yandex-weather/)
* ⚠️ [Yandex search](https://addons.mozilla.org/firefox/addon/yandex-search-english/)
* ⚠️ [Yandex - Homepage](https://addons.mozilla.org/firefox/addon/yandex-homepage/)
* ⚠️ [Yandex.Bar](https://addons.mozilla.org/firefox/addon/yandexbar/)
* ⚠️ [YouTube Flash Video Player](https://addons.mozilla.org/firefox/addon/youtube-flash-video-player/)
* ⚠️ [YouTube Search Engine](https://addons.mozilla.org/firefox/addon/youtube-search-engine/)
* ⚠️ [ZenMate Free VPN](https://addons.mozilla.org/firefox/addon/zenmate-free-vpn-best/)

Please reach out and/or file an issue if you believe any of these entries should be removed, or if you feel an extension should be added that meets the above criteria.
