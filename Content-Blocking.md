# Everything to do with Content Blocking in Phoenix

Phoenix includes the [uBlock Origin](github.com/gorhill/uBlock) extension for strong protection against advertising, tracking, phishing, scams, annoyances, & malicious domains.

We include our own custom configuration, which enables the following lists by default:

* [Actually Legitimate URL Shortener Tool](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/LegitimateURLShortener.txt)
* [AdGuard – Ads](https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt)
* [AdGuard - Cookie Notices](https://filters.adtidy.org/extension/ublock/filters/18.txt)
* [AdGuard - Mobile Ads](https://filters.adtidy.org/extension/ublock/filters/11.txt)
* [AdGuard - Mobile App Banners](https://filters.adtidy.org/extension/ublock/filters/20.txt)
* [AdGuard – Other Annoyances](https://filters.adtidy.org/extension/ublock/filters/21.txt)
* [AdGuard – Popup Overlays](https://filters.adtidy.org/extension/ublock/filters/19.txt)
* [AdGuard - Social Widgets](https://filters.adtidy.org/extension/ublock/filters/4.txt)
* [AdGuard – Widgets](https://filters.adtidy.org/extension/ublock/filters/22.txt)
* [AdGuard Tracking Protection](https://filters.adtidy.org/extension/ublock/filters/3.txt)
* [AdGuard URL Tracking Protection](https://filters.adtidy.org/extension/ublock/filters/17.txt)
* [BadBlock - Unsafe](https://badblock.celenity.dev/abp/unsafe.txt)
* [Block Outsider Intrusion into LAN](https://ublockorigin.github.io/uAssets/filters/lan-block.txt)
* [Block third party fonts](https://raw.githubusercontent.com/yokoffing/filterlists/main/block_third_party_fonts.txt)
* [Dan Pollock’s hosts file](https://someonewhocares.org/hosts/hosts)
* [Dandelion Sprout's Anti-Malware List](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Dandelion%20Sprout's%20Anti-Malware%20List.txt)
* [Divested Fingerprinting Blocklist](https://divested.dev/blocklists/Fingerprinting.ubl)
* [EasyList](https://ublockorigin.github.io/uAssets/thirdparties/easylist.txt)
* [EasyList - Chat Widgets](https://ublockorigin.github.io/uAssets/thirdparties/easylist-chat.txt)
* [EasyList - Cookie Notices](https://ublockorigin.github.io/uAssets/thirdparties/easylist-cookies.txt)
* [EasyList – Newsletter Notices](https://ublockorigin.github.io/uAssets/thirdparties/easylist-newsletters.txt)
* [EasyList - Notifications](https://ublockorigin.github.io/uAssets/thirdparties/easylist-notifications.txt)
* [EasyList - Other Annoyances](https://ublockorigin.github.io/uAssets/thirdparties/easylist-annoyances.txt)
* [EasyList - Social Widgets](https://ublockorigin.github.io/uAssets/thirdparties/easylist-social.txt)
* [EasyPrivacy](https://ublockorigin.github.io/uAssets/thirdparties/easyprivacy.txt)
* [Fanboy - Anti-Facebook](https://secure.fanboy.co.nz/fanboy-antifacebook.txt)
* [FMHY Unsafe sites filterlist - Plus](https://raw.githubusercontent.com/fmhy/FMHYFilterlist/main/filterlist.txt)
* [HaGeZi - Multi PRO++](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/pro.plus.txt)
* [HaGeZi's Dynamic DNS Blocklist](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/dyndns.txt)
* [HaGeZi's Threat Intelligence Feeds](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/tif.txt)
* [Online Malicious URL Blocklist](https://malware-filter.gitlab.io/urlhaus-filter/urlhaus-filter-ag-online.txt)
* [Peter Lowe’s Ad and tracking server list](https://pgl.yoyo.org/adservers/serverlist.php?hostformat=hosts&showintro=1&mimetype=plaintext)
* [Phishing URL Blocklist](https://malware-filter.gitlab.io/phishing-filter/phishing-filter.txt)
* [uBlock filters – Ads](https://ublockorigin.github.io/uAssets/filters/filters.txt)
* [uBlock filters – Annoyances](https://ublockorigin.github.io/uAssets/filters/annoyances.txt)
* [uBlock filters – Badware risks](https://ublockorigin.github.io/uAssets/filters/badware.txt)
* [uBlock filters - Cookie Notices](https://ublockorigin.github.io/uAssets/filters/annoyances-cookies.txt)
* [uBlock filters – Privacy](https://ublockorigin.github.io/uAssets/filters/privacy.txt)
* [uBlock filters – Quick fixes](https://ublockorigin.github.io/uAssets/filters/quick-fixes.txt)
* [uBlock filters – Unbreak](https://ublockorigin.github.io/uAssets/filters/unbreak.txt)
* [yokoffing's click2load filters](https://raw.githubusercontent.com/yokoffing/filterlists/main/click2load.txt)

In addition to these lists, we also add the following built-in for you to choose from (These are **not** enabled by default):

* [1Hosts (Pro)](https://badmojr.gitlab.io/1hosts/Pro/adblock.txt)
* [AMP Hosts](https://www.github.developerdan.com/hosts/lists/amp-hosts-extended.txt)
* [BadBlock Lite](https://badblock.celenity.dev/abp/badblock_lite.txt)
* [BadBlock](https://badblock.celenity.dev/abp/badblock.txt)
* [BadBlock+](https://badblock.celenity.dev/abp/badblock_plus.txt)
* [Bypass Paywalls Clean filters](https://gitflic.ru/project/magnolia1234/bypass-paywalls-clean-filters/blob/raw?file=bpc-paywall-filter.txt)
* [Dandelion Sprout's Annoyances List](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/AnnoyancesList)
* [Developer Dan's Ads & Tracking](https://www.github.developerdan.com/hosts/lists/ads-and-tracking-extended.txt)
* [Divested Combined Blocklist](https://divested.dev/hosts-domains-wildcards)
* [DRM Blocklist](https://badblock.celenity.dev/abp/drm.txt)
* [FMHY Unsafe sites filterlist - Basic](https://raw.githubusercontent.com/fmhy/FMHYFilterlist/main/filterlist-basic.txt)
* [HaGeZi - Multi LIGHT](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/light.txt)
* [HaGeZi - Multi NORMAL](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/multi.txt)
* [HaGeZi - Multi PRO](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/pro.txt)
* [HaGeZi - Multi ULTIMATE](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/ultimate.txt)
* [HaGeZi's Badware Hoster Blocklist](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/hoster.txt)
* [HaGeZi's Gambling Blocklist](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/gambling.txt)
* [HaGeZi's Most Abused TLDs](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/spam-tlds-ublock.txt)
* [HaGeZi's Threat Intelligence Feeds - Medium](https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/tif.medium.txt)
* [Newly Registered Domains (14 Days)](https://raw.githubusercontent.com/xRuffKez/NRD/main/nrd-14day_adblock.txt)
* [oisd](https://big.oisd.nl/)
* [oisd nsfw](https://nsfw.oisd.nl/)
* [Steven Black (Unified)](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts)
* [YouTube Anti-Shorts](https://raw.githubusercontent.com/brave/adblock-lists/master/brave-lists/yt-shorts.txt)
* [YouTube Neuter](https://raw.githubusercontent.com/mchangrh/yt-neuter/main/yt-neuter.txt)
* [YouTube Neuter - SponsorBlock Supplement](https://raw.githubusercontent.com/mchangrh/yt-neuter/main/filters/sponsorblock.txt)

**NOTE:** Do not unnecessarily combine lists. For instance, if you use `HaGeZi - Multi ULTIMATE`, you should disable `HaGeZi - Multi LIGHT, NORMAL, PRO, & PRO++`. Same for the `BadBlock` lists. This will unnecessarily & fairly severely degrade your performance, without any gain or actual benefit, since all rules covered by lower tiers are also covered by the higher tiers.

We would **highly** recommend users leave `HaGeZi's Threat Intelligence Feeds` enabled - However, if you are on a lower end device & the list is simply too much to process, you could consider disabling it & using `HaGeZi's Threat Intelligence Feeds - Medium` instead. **Do not keep both enabled at once, see above.**

We would generally recommend users stick to our default selection of lists - as they are carefully considered & of the highest quality possible. The other lists we build in can be desirable though depending on you, your device, & your personal preference.

If you have any suggestions for lists we should add - or feel that any should be removed, please reach out and/or file an issue!