# donation-portal

[![CodeFactor](https://www.codefactor.io/repository/github/kiwix/donation-portal/badge)](https://www.codefactor.io/repository/github/kiwix/donation-portal)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Docker](https://ghcr-badge.egpl.dev/kiwix/donation-portal/tags?ignore=&label=donation-portal)](https://ghcr.io/kiwix/donation-portal)

This is an **internal tool** that is used to collect donations.
It is continuously deployed and there are thus NO CHANGELOG at this stage.

It is a server-side helper to allow [kiwix-apple](https://github.com/kiwix/kiwix-apple) reader
users to make donations using ApplePay (via Stripe).

> [!WARNING]
> While it will ultimately support other platforms and workflows (replace donorbox), it has been developed alongside the Apple Reader, with its constraints, and should not be considered generic at the moment.

## Deployments

- [`staging.api.donation.kiwix.org/v1`](https://staging.api.donation.kiwix.org/v1)
- [`api.donation.kiwix.org/v1`](https://api.donation.kiwix.org/v1)

## Constraints

- Our Payment Processor is [Stripe](https://stripe.com).
- As little as possible custom code in the readers and here.
- Stateless for security, privacy and maintenance concerns.
- Completely automated.
- Identifiable sources of donation.

## Apple reader case

- Supports both single donations and monthly donations (subscriptions)
- Offers three currencies: `CHF` (ours), `USD` and `EUR`
- Suports a custom amount
- **Only supports Apple Pay**
- Uses [StripeApplePay](https://github.com/stripe/stripe-ios/blob/master/StripeApplePay/README.md) instead of complete Stripe SDK,
- On Apple-guarded platforms, non-ApplePay users are told to go to the website
- On macOS dmg, donation links to https://donate.kiwix.org/

See also the [Donation-UX-Flow](https://github.com/kiwix/overview/wiki/Donation-UX-Flow)

Note: Apple Pay requires a good deal of certificates to work: a Payment Processing one for which Stripe owns the private key, a Merchant ID one that we expose on this domain, and domain-related ones.

## Setup

If your client requires our Stripe *Publishable Key* (starting with `pk_`), do not hard code it in your app. Not as a security measure (it's public) but to allow us the flexibility of changing it.

Instead retrieve it from [`GET /stripe/config`](https://api.donation.kiwix.org/v1/#/stripe/get_config_stripe_config_get).

## Single donation

A single donation is just a payment to us of an arbitrary amount.

In a regular Stripe flow, an app would create a [`PaymentIntent`](https://docs.stripe.com/api/payment_intents/) via [`POST /stripe/payment-intent`](https://api.donation.kiwix.org/v1/#/stripe/create_payment_intent_stripe_payment_intent_post).

The `PI` will be created with our Stripe *Secret Key* and return a client secret that the SDK will leverage to complete the payment.
API will be informed of result via a webhook.

When creating a `PI`:

- `currency` is the three letter code of supported currency.
- `amount` is an `integer` containing any floating value. Ex: $15.76 is sent as `1576`.
- `lang` is the ISO-639-1 code of the language of the user. Might be used in future communications.
- `origin` is the app/platform initiating the donations. Ex: `iPhone`, `mac`, `android`, `windows`.

## Monthly donations

A *monthly* donation is more involved than a single one and happens in a couple of (automated) steps"

1. Client app requests a [`SetupIntent`](https://docs.stripe.com/api/setup_intents/) via [`POST /stripe/setup-intent`](https://api.donation.kiwix.org/v1/#/stripe/create_setup_intent_stripe_setup_intent_post). Customer's `email` is required here.
1. API fails with `409` if that customer (`email`) already has a subscription (we don't want to handle this ATM).
1. `SetupIntent` is created with our Stripe *Secret Key* and we return as client secret for the SDK.
1. 📲 SDK communicates with Stripe to complete the process. From app's POV, the process is completed.
1. Stripe informs us that it confirmed payment method for that customer (webhook).
1. API records that confirmed payment method (we only support cards) as [`Customer`](https://docs.stripe.com/api/customers)'s default payment method.
1. API then creates a Stripe [`Subscription`](https://docs.stripe.com/api/subscriptions) configured for automatic-charging, *every month* with the amount from the `SI`[^1]. It needs to reference a Stripe [`Product`](https://docs.stripe.com/api/products) so we have one configured named *Monthly donation*.
1. Stripe automatically initiates an invoice and payment. A failed initial payment stills records the `Subscription`.
1. Stripe informs us that the `Subscription` has been created (webhook).
1. We send an email to the user linking to the online (Stripe hosted) invoice and a link to *manage the subscription*.

**Important**:

- `SI` provides us a hold on a `Customer`'s payment method. When creating the `Subscription`, we decide to act according to what was displayed in the app (say USD5 monthly) but we could charge USD1,000 daily. Requires trust and care.
- A good part of the workflow happens after the `SI` is created and returned to the app so the app is unaware of whether the subscription has been actually created. ATM we're OK assuming it did but we might want to stall process in-app and check actual status with the API in the future.
- It is expected, the decent thing and potentially required by payment or platform partners that subscription be cancellable easily. We chose to send an email at subsription time with a link to do so.
- The API hosts a minimalist WebUI that answers at [`GET /cancel/{sub_id}`](https://api.donation.kiwix.org/v1/#/stripe/cancel_ui_stripe_cancel__subscription_id__get) (confirmation) and [`POST /cancel/{sub_id}`](https://api.donation.kiwix.org/v1/#/stripe/cancel_subscription_stripe_cancel_subscription_post) (action).
- There is no *management* of the `Subscription`: changing amount, pausing, resuming nor even details retrieval (cancel UI does show details though)/
- The email we send to users is sent via [Mailgun](https://app.mailgun.com) using a mailgun template (stored and edited there)
- If a subscription payment fails in the future, Stripe automatically sends emails to the Customer (as we configured it on Stripe).

---

### Sample email
![email-monthly](email-monthly.png)

### Sample cancel WebUI
![cancel-sub](cancel-sub.png)
