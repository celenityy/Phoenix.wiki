# Fingerprinting Protection Overrides

By default, Phoenix [provides strong fingerprinting protection](./Features#-fingerprinting) via a hardened configuration of Mozilla's [Suspected Fingerprinters Protection *(FPP)*](https://support.mozilla.org/kb/firefox-protection-against-fingerprinting#w_suspected-fingerprinters).

These protections can sometimes cause breakage or undesired issues for users, so to mitigate/circumvent these problems, we set per-site overrides as needed. In other cases, we may enable additional targets to strengthen fingerprinting protection for certain websites if we're able to. **Note that some overrides may not apply unless a specific target is active**.

This page is meant to serve as a reference and document the FPP overrides we set.

## All Platforms

These apply to **all** Phoenix configs, **regardless of platform**.

### Unbreak

#### <details><summary>1st-party</summary>



</details>

#### 3rd-party

### Harden

#### <details><summary>1st-party</summary>

* **Amazon** - Blocks canvas data extraction before user input **(`+CanvasExtractionBeforeUserInputIsBlocked`)**

    * *<details><summary>Impacted domains</summary>*

        amazon.ae
        amazon.ca
        amazon.cn
        amazon.co.jp
        amazon.co.uk
        amazon.co.za
        amazon.com
        amazon.com.au
        amazon.com.be
        amazon.com.br
        amazon.com.tr
        amazon.com.mx
        amazon.de
        amazon.eg
        amazon.es
        amazon.fr
        amazon.ie
        amazon.in
        amazon.it
        amazon.nl
        amazon.pl
        amazon.sa
        amazon.se
        amazon.sg

    </details>

</details>

#### 3rd-party

## Desktop

These overrides **only** apply to **Desktop**.

### 1st-party

### 3rd-party

## Android

These overrides **only** apply to **Android**.

### 1st-party

### 3rd-party
