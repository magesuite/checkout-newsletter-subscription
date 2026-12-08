# MageSuite_CheckoutNewsletterSubscription

## Overview

- Module: `MageSuite_CheckoutNewsletterSubscription`
- Namespace: `MageSuite\CheckoutNewsletterSubscription`
- Package: `creativestyle/magesuite-checkout-newsletter-subscription`
- GitLab repo: `magesuite/checkout-newsletter-subscription`
- Project: reusable MageSuite module (config options from IPET-1920 / IPET-2235 of the IPET client project)
- Depends on:
  - `Magento_Checkout`: payment information APIs, config provider, checkout JS
  - `Magento_Newsletter`, `Magento_Quote` (not declared in `module.xml`): subscription manager, subscriber model, `quote` column
  - theme-creativeshop (not declared): `Magento_Checkout/js/next-button` (target of a mixin) and the `newsletter-subscribe` display area in `Magento_Checkout/web/template/sidebar.html`
- Admin config: MageSuite tab, section `checkout_newsletter_subscription` (default scope only), groups `logged_in_customer`, `guest_customer`
- ACL: `MageSuite_CheckoutNewsletterSubscription::config`
- Config reader: `Helper/Configuration.php`

## Summary

Adds a "Sign Up for Newsletter" checkbox to the checkout sidebar before Place Order and subscribes the order's email after a successful order. Visibility and default checked state are configurable separately for logged-in customers and guests and per subscription status (subscribed, unsubscribed, not activated); for guests the state is refreshed from an anonymous REST endpoint once the email is known.

## Features

### 1. Checkbox state (IPET-1920, IPET-2235, MGS-5877)

- Entry: `Model/NewsletterCheckboxConfigProvider.php` in `checkoutConfig.newsletter_checkbox` (`etc/frontend/di.xml`); `Service/GuestConfigManagement.php` via `etc/webapi.xml` POST `/V1/checkout_newsletter_subscription/guest/getFieldConfig` (`anonymous`); component `view/frontend/web/js/newsletter-subscribe.js` added in `view/frontend/layout/checkout_index_index.xml` under `sidebar.summary.before-place-order`
- Config: `checkout_newsletter_subscription/{logged_in_customer|guest_customer}/is_visible` (default `1`), `is_visible_for_subscribed`, `is_checked_by_default`, `is_checked_for_unsubscribed`, `is_checked_for_not_active` (all `0`)
- Logic:
  - status subscribed -> `is_visible_for_subscribed`, else `is_visible`
  - checked: unsubscribed -> `is_checked_for_unsubscribed`, not active -> `is_checked_for_not_active`, else `is_checked_by_default`
  - guests get `is_visible` / `is_checked_by_default` at page load; the mixin `web/js/model/next-button-ext.js` on `continueToPayment` calls the endpoint with `quote.guestEmail` and updates the observables
  - output also has `isSubscriptionExist` and `isSubscriptionConfirmed` (IPET-2235) for theme use
- Gotchas:
  - the guest endpoint is anonymous and returns subscription status for any email posted to it (email enumeration)
  - the observables are defined on the component prototype, so `newsletterSubscribe()` in the mixin updates the rendered instance; keep them shared
  - config is read at default scope only (`isSetFlag()` without scope)
  - before MGS-5877 the guest endpoint read the logged-in settings

### 2. Subscribe after order

- Why: subscribe the customer or guest email when the checkbox was ticked
- Entry: JS mixins `web/js/model/place-order-ext.js` and `set-payment-information-ext.js` -> `assigner.js` set `paymentMethod.extension_attributes.newsletter_subscribe` from `[name="checkout-newsletter-subscribe"]`; plugins `Plugin/Magento/Checkout/Api/{PaymentInformationManagementInterface,GuestPaymentInformationManagementInterface}/NewsletterSubscribe.php`, `before` `savePaymentInformation` and `savePaymentInformationAndPlaceOrder`, `etc/di.xml` (global), sortOrder 100; observer `Observer/SubscribeCustomerByQuote.php` on `sales_model_service_quote_submit_success` (`etc/events.xml`, global)
- DB: `quote.newsletter_subscribe` (smallint, nullable); extension attribute `newsletter_subscribe` on `Magento\Quote\Api\Data\PaymentInterface`
- Logic:
  - `Model/Command/AssignNewsletterFlag.php` sets the quote flag to 1 or null; the quote is saved later by the core flow
  - `Model/Command/SubscribeByQuote.php`: flag 1 -> `subscribeCustomer()` when a customer with the quote email exists, else `subscribe(email)`
  - exceptions are logged and never break the order
- Gotchas:
  - the flag travels on the payment extension attributes, not the billing address (IPET-1756: the address attribute was always false)
  - an unticked checkbox does nothing; existing subscriptions are never changed to unsubscribed
  - a payment method placing orders outside these two APIs or JS actions does not carry the flag

## Known inaccuracies

- `module.xml` lacks `Magento_Newsletter` and `Magento_Quote`
- commit "RK-91 add newsletter flag" cites RK-91, a newsletter page styling ticket
- IPET-1920 also asked to store unticked emails as "Not Activated" and remember the choice in a cookie; neither is in this module
- `etc/changelog.xml` stops at 2.1.1; the payment-attribute flag, MGS-5688 and MGS-5877 are not listed

## Tests

- `Test/Integration/Model/Command/SubscribeByQuoteTest.php`: flagged guest quote is subscribed after `submit()`
- `Test/Unit/Service/GuestConfigManagementTest.php`: guest endpoint reads guest paths per status
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-checkout-newsletter-subscription/Test/Integration/` (run as in `mgs-cli`)
- Not covered: plugins assigning the flag, logged-in config provider
