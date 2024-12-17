# 🔎 Search

Firefox's default search engine is Google.

Google's values are very clearly not aligned with ours - so Phoenix has instead opted for a more private search engine as our default, [Brave Search](https://search.brave.com/).

Brave Search was chosen due to its strong focus on privacy, independent index, high quality results, & lack of censorship, among other factors.

Note that after installing Phoenix, **Firefox will always ask you before changing your default search engine to Brave**. You are always in control of what engine you want to use. 

**In addition to Brave Search & Firefox's built-in search engines, Phoenix also adds the following for you to choose from**:

* [DuckDuckGo HTML](https://html.duckduckgo.com/html/)
* [DuckDuckGo Lite](https://lite.duckduckgo.com/lite/)
* [Ecosia](https://www.ecosia.org/)
* [Kagi](https://kagi.com/)
* [Kagi HTML](https://kagi.com/html)
* [MetaGer](https://metager.org/)
* [Mojeek](https://www.mojeek.com/)
* [Mullvad Leta](https://leta.mullvad.net/)
* [Qwant](https://www.qwant.com/)
* [Qwant Junior](https://www.qwantjunior.com/)
* [Startpage](https://www.startpage.com/)
* [Swisscows](https://swisscows.com/)

Phoenix also gives you the option to use no search engine at all!

We're able to accomplish this through creating & installing our own search "extensions"...

* Our extensions have no permissions, no actual code, & do not run in the background. They are simply basic config files with a favicon & extension icon (Hence why "extensions" is in quotes). You can see the source code [here](https://codeberg.org/celenity/Phoenix/src/branch/main/extensions).
* Due to Firefox's nature, if we were to ever add any permissions (We won't), you would always be prompted first.
* This is the same way Firefox's built-in search engines work. (Only difference is Mozilla hides the search extensions from view, but they can still be seen under `about:support`, Phoenix does uninstall the extensions for Google, Bing, eBay, & Amazon, but you can still see ex. `ddg@search.mozilla.org`)
* While there are lots of search extensions available on the AMO already (Including from the search engines themselves) - we chose to create our own so that we're always in control & are able to protect the privacy, security, & best interests of our users.
* Our extensions are signed by Mozilla.
* The extensions are built with MV3 & the latest standards, going above & beyond all of Mozilla's recommended practices.
* Downloads & updates are installed through HTTPS directly from us.
* Updates are verified through SHA512 hashes.
* The extension ID is verified that it matches the downloaded extension from our `policies.json` file.
* 2FA is enabled & active through hardware keys on all of my accounts.
* You can disable any of our added search engines 'extensions' through `about:addons` if desired (You can also simply remove the search engines in `about:preferences#search`).

While Mozilla does offer a [SearchEngines](https://mozilla.github.io/policy-templates/#searchengines-this-policy-is-only-available-on-the-esr) policy, it is unfortunately only supported on ESR versions of Firefox, meaning we can't take advantage of it. Mozilla claims the reasoning for this is to prevent search hijacking. We disagree that this is effective to prevent that, and believe that Mozilla should remove this arbitrary restriction.

Until/if Mozilla changes their stance, this approach is the best option we have. We have taken extreme caution, going above and beyond, and putting privacy & security first, just like everything else we do. The search engine is such a critical part of the browsing experience - and having a default of Google is simply unacceptable. Our users need bettter - and we want to give them that option, as well as the ability to easily choose from other reputable engines straight from the browser.
