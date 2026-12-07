# aamarPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `aamarpay`
- Class: `Modules\PaymentGateways\Aamarpay\AamarpayGateway`
- Installed path: `modules/payment-gateways/aamarpay/AamarpayGateway.php`

## Settings

- `store_id` (text), required — Store ID
- `signature_key` (password), required — Signature Key

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
