# Stripe integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `stripe`
- Class: `Modules\PaymentGateways\Stripe\StripeGateway`
- Installed path: `modules/payment-gateways/stripe/StripeGateway.php`

## Features

- `refunds` — refunds through the API
- `webhooks` — signed webhook notifications

## Settings

- `publishable_key` (text) — Publishable Key. pk_test_… or pk_live_…
- `secret_key` (password), required — Secret Key. sk_test_… / sk_live_… or a restricted rk_ key with Checkout, PaymentIntents and Refunds write access.
- `webhook_secret` (password) — Webhook Signing Secret. whsec_… from Developers → Webhooks. Subscribe to checkout.session.completed and checkout.session.async_payment_succeeded.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
