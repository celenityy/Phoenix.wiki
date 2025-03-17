# 🌐 Website Compatibility

Documenting websites that have issues with Phoenix & why, as well as fixes if applicable

Please report any breakage as you encounter it!

___

**Note for users of Android 10 and lower**:

In order to fix display of emojis *(See [here](https://tmh.conlang.org/emoji-language/all-emoji.html) for a testing page)*, you may need to add `-FontVisibilityBaseSystem,-FontVisibilityLangPack` to `privacy.fingerprintingProtection.overrides`

___

www.**amazon.com** *(Prime Video)* - Requires DRM for video playback

search.**brave.com** - Requires permission granted to extract *(randomized)* canvas data for Maps functionality

**bsky.app** - Requires permission granted to extract *(randomized)* canvas data to add a profile picture

www.**coolmathgames.com** - Some games may require permission granted to extract *(randomized)* canvas data

**favicon.io** - Requires permission granted to extract *(randomized)* canvas data

toji.**github.io** - Requires `dom.webgpu.enabled` set to `true` for core functionality

**gitlab.com** - Requires permission granted to extract *(randomized)* canvas data to add a public avatar

www.**instagram.com** - Requires `network.http.referer.defaultPolicy.trackers` set to `2` for external embeds to display properly *([Ex.](https://www.ndtv.com/entertainment/bharti-singh-and-husband-haarsh-limbachiyaa-announce-pregnancy-see-trending-post-2646359))* - *https://gitlab.com/ironfox-oss/IronFox/-/issues/55*

www.**jerseymikes.com** - Requires permission granted to extract *(randomized)* canvas data for the map to display properly

www.**netflix.com** - Requires DRM for video playback

www.**photopea.com** - Requires permission granted to extract *(randomized)* canvas data

app.**plex.tv** - Requires DRM for playback of certain movies & TV shows provided by Plex. Other movies & TV shows provided by Plex may still play, but only at a lower quality. These issues do **not** impact local media

www.**pogo.com** - Requires adding `-CanvasExtractionFromThirdPartiesIsBlocked` to `privacy.fingerprintingProtection.overrides` and granting permission to extract *(randomized)* canvas data

www.**pornhub.com** - Requires permission granted to extract *(randomized)* canvas data for thumbnail seeking

**twitter.com**/**x.com** - Requires permission granted to extract *(randomized)* canvas data to add a profile picture

**viliusle.github.io** - Requires permission granted to extract *(randomized)* canvas data for extracting/saving projects *(https://codeberg.org/celenity/Phoenix/issues/68)*

www.**perplexity.ai** - Requires `beacon.enabled` set to `true` for core functionality *(https://gitlab.com/ironfox-oss/IronFox/-/issues/43)*

app.**watchduty.org** - Requires permission granted to extract *(randomized)* canvas data for certain display issues

**webgpu.github.io** - Requires `dom.webgpu.enabled` set to `true` for core functionality

studio.**youtube.com** - Requires permission granted to extract *(randomized)* canvas data to display/add a channel banner under `Customization`

## Extended:

The following are **only** problems on Phoenix's **Extended** config.

appleid.**apple.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for certain icons to display *(such as the "X" in the top left corner of the box when adding a payment method)*

auth.**ente.io** - Requires `javascript.options.wasm` set to `true` for core functionality

beta.maps.**apple.com** - Requires `webgl.disabled` set to `false`

**beacondb.net** - Requires `webgl.disabled` set to `false` for the map to display

search.**brave.com** - Requires `javascript.options.wasm` set to `true` for CAPTCHAs, and requires `webgl.disabled` set to `false` for Maps functionality

www.**chipotle.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for Order Checkout/Payment

app.**cinny.in** - Requires `javascript.options.wasm` set to `true`

www.**cnn.com** - Requires `media.autoplay.blocking_policy` set to `0` for video playback - *([Ex.](https://www.cnn.com/2025/03/11/europe/analysis-ukraine-russia-ceasefire-proposal-intl-latam/index.html))* - *https://gitlab.com/ironfox-oss/IronFox/-/issues/57*

www.**coolmathgames.com** - Requires `webgl.disabled` set to `false` for games. Some games may also require `javascript.options.wasm` set to `true` & permission granted to autoplay media

www.**crazygames.com** - Requires `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false` for games. Some games *(Ex. [https://www.crazygames.com/game/tag-2-3-4-players](https://www.crazygames.com/game/tag-2-3-4-players))* may also require `network.http.referer.XOriginPolicy` set to `1` (or `0`)

**discord.com** - Requires `media.peerconnection.ice.default_address_only`, `media.peerconnection.ice.no_host`, & `media.peerconnection.ice.relay_only` set to **`false`** for calling

track.**doordash.com** - Requires `webgl.disabled` set to `false` for the map to display

app.**element.io** - Requires `javascript.options.wasm` set to `true`

www.**emulatrix.com** - Requires `webgl.disabled` set to `false`

**fandango.com** - Requires `javascript.options.wasm` set to `true` for various functionality *(ex. `Sign-in` & `FanRewards Points`)*

drive.**google.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for video playback

earth.**google.com** - Requires `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false`

photos.**google.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for video playback

binbashbanana.**github.io** - Requires `javascript.options.wasm` set to `true` 

grubbyplaya.**github.io** - Requires `javascript.options.wasm` set to `true`

udbsite.**github.io** - Requires `javascript.options.wasm` set to `true`

vinmannie.**github.io** - Requires `javascript.options.wasm` set to `true`

amazon-web.**grubhub.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`)

www.**instagram.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for external embeds to display properly *([Ex.](https://www.ndtv.com/entertainment/bharti-singh-and-husband-haarsh-limbachiyaa-announce-pregnancy-see-trending-post-2646359))* - *https://gitlab.com/ironfox-oss/IronFox/-/issues/55*

www.**ivpn.net** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for payment

www.**jerseymikes.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for Order Checkout/Payment, and requires `webgl.disabled` set to `false` for selecting a store location

**keyoxide.org** - Requires `javascript.options.wasm` set to `true` for verifying certain account proofs - *([ex.](https://keyoxide.org/1bbdc23d1853255d6415d2ec814edf851aab370e))*

www.**kraken.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for account log-in/sign-up

**krunker.io** - Requires `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false`

www.**nytimes.com** - Requires adding `{"firstPartyDomain": "nytimes.com", "overrides": "-JSDateTimeUTC"}` to `privacy.fingerprintingProtection.granularOverrides` for **Wordle**

**p-bandai.com** - Requires `javascript.options.wasm` set to `true` for selecting items on the front page

www.**photopea.com** - Requires `javascript.options.wasm` set to `true`

www.**pixiv.net** - Requires `network.http.referer.XOriginPolicy` set to `0` for images to display

www.**pogo.com** - Requires `network.http.referer.XOriginPolicy` set to `0` & `webgl.disabled` set to `false`

wallet.**proton.me** - Requires `javascript.options.wasm` set to `true`

www.**quranbookk.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) *(https://gitlab.com/ironfox-oss/IronFox/-/issues/28)*

**toji.github.io** - Requires `webgl.disabled` set to `false` for core functionality

**twitter.com**/**x.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for images to appear in DMs, and requires `media.peerconnection.ice.no_host` & `media.peerconnection.ice.relay_only` set to `false` for speaking in Spaces

element.**unredacted.org** - Requires `javascript.options.wasm` set to `true`

reg.**usps.com** - Requires `javascript.options.wasm` set to `true` for account sign-in *(https://gitlab.com/ironfox-oss/IronFox/-/issues/35)*

app.**watchduty.org** - Requires `webgl.disabled` set to `false` for core functionality

**webglsamples.org** - Requires `webgl.disabled` set to `false` for core functionality
