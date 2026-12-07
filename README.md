# aamarPay for MyBill

Cards, bKash, Nagad, Rocket and internet banking in Bangladesh through the aamarPay JSON API.

This is the official aamarPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- aamarPay website: https://aamarpay.com
- aamarPay API documentation: https://aamarpay.readme.io/reference/initiate-payment-json

## Supported currencies

BDT and USD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **aamarPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the aamarPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Store ID | text | Yes |
| Signature Key | password | Yes |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-aamarpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
