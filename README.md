# Stripe for MyBill

Cards, Apple Pay and Google Pay through Stripe Checkout, with signed webhooks and API refunds.

This is the official Stripe payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Stripe website: https://stripe.com
- Stripe API documentation: https://docs.stripe.com/api/checkout/sessions

## What it does

- Refunds through the API
- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, AUD, CAD, SGD, MYR, INR, AED, SAR, JPY, CHF, SEK, NZD and HKD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Stripe** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Stripe credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Publishable Key | text | No |
| Secret Key | password | Yes |
| Webhook Signing Secret | password | No |

- **Publishable Key** — pk_test_… or pk_live_…
- **Secret Key** — sk_test_… / sk_live_… or a restricted rk_ key with Checkout, PaymentIntents and Refunds write access.
- **Webhook Signing Secret** — whsec_… from Developers → Webhooks. Subscribe to checkout.session.completed and checkout.session.async_payment_succeeded.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-stripe/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
