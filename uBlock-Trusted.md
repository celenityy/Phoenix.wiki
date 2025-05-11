# uBlock Origin Trusted filters

[By default](https://github.com/gorhill/uBlock/wiki/Advanced-settings#trustedlistprefixes), uBlock Origin grants its default `uBlock` filterlists permission to use special [`trusted`](https://github.com/gorhill/uBlock/wiki/Dashboard:-My-filters#allow-custom-filters-requiring-trust) filters. These `trusted` filters allow their lists to **[directly execute code on web pages](https://github.com/gorhill/uBlock/wiki/Dashboard:-My-filters#allow-custom-filters-requiring-trust)**, **[set cookies with arbitrary values](https://github.com/gorhill/uBlock/wiki/Resources-Library#trusted-scriptlet-14)**, **[set local storage items with arbitrary values](https://github.com/gorhill/uBlock/wiki/Resources-Library#trusted-set-local-storage-itemjs-)**, and more.

Due to the privacy & security risks, Phoenix **disables** the ability for the `uBlock` filterlists to use `trusted` filters, while still enabling the lists themselves by default. We do this by slightly modifying the lists' *(with the exception of `uBlock filters – Cookie Notices`, see below)* identifiers in our [assets.json](https://codeberg.org/celenity/Phoenix/src/branch/pages/uBlock/assets.json) from `ublock-` to `ublock0-`.

**The majority of the `uBlock` filterlists do not make wide use of `trusted` filters** *(with the exception of `uBlock filters – Cookie Notices`, see below)*, so there's little difference in terms of the effectiveness of content blocking without these `trusted` rules in our testing.

**It should be noted that the `uBlock filters – Cookie Notices` list will not function without access to `trusted` filters**. This is why we disable it by default and separate it from the other `Cookie notices` lists, unlike standard uBlock Origin. **Enabling the `uBlock filters – Cookie Notices` filterlist will give it the ability to use `trusted` filters. Proceed at your own caution, and decide for yourself whether the 

Disabling the `uBlock` filterlists' ability to use `trusted` filters by default provides users with a more private & secure browsing experience, due to the reasons mentioned above. It also gives the user more control - as the user can now decide whether they're comfortable granting this special access to these lists, instead of that choice being made for them with a hidden default.

Regardless, **at the cost of privacy & security**, you can re-enable the ability for uBlock Origin's filterlists to use 
