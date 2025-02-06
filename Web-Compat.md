# 🌐 Website Compatibility

Documenting websites that have issues with Phoenix & why, as well as fixes if applicable

Please report any breakage as you encounter it!

www.**amazon.com** *(Prime Video)* - Requires DRM for video playback

www.**netflix.com** - Requires DRM for video playback

app.**plex.tv** - Movies & Shows provided by Plex may stream at a lower quality or complain due to lack of DRM. Does not impact local media

### HARDENED:

The following are **only** problems on our **Hardened** config.

appleid.**apple.com** - Certain icons (such as the "X" in the top left corner of the box when adding a payment method) won't display unless `network.http.referer.XOriginPolicy` is set to `1` (or `0`)

beta.maps.**apple.com** - Requires `webgl.disabled` set to `false`

search.**brave.com** - Requires `webgl.disabled` set to `false` & permission granted to extract canvas data for Maps functionality, also requires `javascript.options.wasm` set to `true` for CAPTCHAs

**bsky.app** - Requires permission granted to extract canvas data for uploading media

www.**chipotle.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for Order Checkout/Payment

app.**cinny.in** - Requires `javascript.options.wasm` set to `true`

www.**coolmathgames.com** - Games require `webgl.disabled` set to `false`, some also require `javascript.options.wasm` set to `true` & may require permission granted to extract canvas data, as well as granted autoplay permission

www.**crazygames.com** - Games require `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false`. Some games (Ex. https://www.crazygames.com/game/tag-2-3-4-players) also require `network.http.referer.XOriginPolicy` set to `1` (or `0`)

app.**element.io** - Requires `javascript.options.wasm` set to `true`

www.**emulatrix.com** - Requires `webgl.disabled` set to `false`

**fandango.com** - Requires `javascript.options.wasm` set to `true` for various functionality (ex. Sign-in & "FanRewards Points")

**favicon.io** - Requires permission granted to extract canvas data

**gitlab.com** - Requires permission granted to extract canvas data to add a public avatar

drive.**google.com** - Requires `network.http.referer.XOriginPolicy` set to `0` for video playback

earth.**google.com** - Requires `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false`

binbashbanana.**github.io** - Requires `javascript.options.wasm` set to `true` 

grubbyplaya.**github.io** - Requires `javascript.options.wasm` set to `true`

udbsite.**github.io** - Requires `javascript.options.wasm` set to `true`

vinmannie.**github.io** - Requires `javascript.options.wasm` set to `true`

amazon-web.**grubhub.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`)

www.**ivpn.net** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for payment

www.**jerseymikes.com** - Requires `webgl.disabled` set to `false` for selecting a store location, & `network.http.referer.XOriginPolicy` set to `0` for Order Checkout/Payment

www.**kraken.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for account log-in/sign-up

**krunker.io** - Requires `javascript.options.wasm` set to `true` & `webgl.disabled` set to `false`

www.**photopea.com** - Requires `javascript.options.wasm` set to `true`

wallet.**proton.me** - Requires `javascript.options.wasm` set to `true`

**twitter.com**/**x.com** - Requires `network.http.referer.XOriginPolicy` set to `1` (or `0`) for images to appear in DMs, requires permission granted to extract canvas data to add a profile picture

element.**unredacted.org** - Requires `javascript.options.wasm` set to `true`

app.**watchduty.org** - Requires `webgl.disabled` set to `false` & permission granted to extract canvas data for certain display issues
