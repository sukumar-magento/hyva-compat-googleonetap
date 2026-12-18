# Mage2Expert Google One Tap Sign In – Hyvä Compatibility

Makes [Mage2Expert Google One Tap Sign In](https://magentoexpert.co.in/extensions/googleonetap.html) work on
stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: Google token verification, sign-in and automatic
registration, redirects, admin settings and the Content Security Policy whitelist for Google. This module only
replaces its RequireJS storefront script with plain JavaScript that uses Hyvä's customer section data, so no
RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Google One Tap Sign In](https://magentoexpert.co.in/extensions/googleonetap.html)
  (`mage2expert/module-googleonetap`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-googleonetap
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the prompt position styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

- The Google One Tap prompt for visitors who are not signed in, on every page (also on full-page-cached pages:
  the signed-in check is done in the browser from Hyvä's customer section data)
- Sign-in / registration through the base module, then the base module's redirect; Hyvä reloads the customer's
  cart, wish list and account data after sign-in
- No prompt for signed-in customers (an open prompt is closed when the customer data shows a signed-in customer)
- The base module's settings: Client ID, Auto Select, Cancel on Tap Outside and Prompt Position
- Inline script registered with Hyvä's CSP helper for strict Content Security Policy mode

## How it works

On Hyvä themes the base module's One Tap template is replaced by a Hyvä version with the same flow and the same
sign-in endpoint. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
