# ❗ Important

Things to note

*Covers important information you need to know*

* By default, Phoenix clears cookes & site data on exit, due to the major privacy benefit this provides. Rather than disable this protection, I would strongly recommend users stick with it & make exceptions for sites they wish to ex. stay logged in to. However, if you truly wish to disable this sanitization, you can toggle it from `about:preferences#privacy` or set `privacy.clearOnShutdown.cookies`, `privacy.clearOnShutdown.offlineApps`, & `privacy.clearOnShutdown_v2.cookiesAndStorage` to `false` in your `about:config`.

* You might notice various search engines listed under `about:addons` or in your extensions menu. These are **not** actual extensions, please see [here](Search.md).

* Phoenix enables [DNS over HTTPS](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/) without fallback & routes traffic through [Quad9](https://quad9.net/) by default, due to the major privacy & security benefits this provides. You can change providers or disable DNS over HTTPS entirely (not recommended) in `about:preferences#privacy`.

* By default, Phoenix disables Autofill/Autocomplete in the URL Bar, to prevent any undesired or accidental connections. You can re-enable it through the `about:config`  by setting `browser.urlbar.autoFill` to `true`.

* Phoenix currently pre-installs [uBlock Origin](https://github.com/gorhill/ublock) *with our custom enhanced configuration, see [here](Content-Blocking.md)* & [Chrome Mask](https://github.com/denschub/chrome-mask). uBlock Origin was added due to the extreme privacy & security benefits it provides *(as well as general usability...)*, & Chrome Mask was added to enhance quality of life & usability. It should be noted that Chrome Mask is developed by a Mozilla employee, & meets high privacy & security standards. If it wasn't for those 2 factors, it likely wouldn't be included. Our goal is to keep included extensions at a minimum, so we probably won't be adding any more for the foreseeable future - but we will look into making a page of certain trustworthy, high quality extensions we recommend using depending on your use case. 

* Phoenix completely removes & disables all DRM technology [due to the extreme privacy, security, & freedom concerns it poses](https://www.eff.org/deeplinks/2017/10/drms-dead-canary-how-we-just-lost-web-what-we-learned-it-and-what-we-need-do-next). This means that certain proprietary streaming services won't play content or will only play content at a lower quality than anticipated. Websites impacted by this are documented [here](Web-Compat.md). I would strongly recommend avoiding these types of streaming services entirely & instead consuming content by other means... but if you do insist on using them (not recommended), I would recommend either streaming this type of content from the provider's app or on a separate device.

* If you have any privacy concerns, see [here](Transparency.md), and [feel free to reach out](https://celenity.dev/contact/)!