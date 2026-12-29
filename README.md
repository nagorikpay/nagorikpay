<p align="center">
  <img src="assets/logo.png" alt="NagorikPay" width="420" />
</p>

<h3 align="center">Online Payment Gateway of Bangladesh</h3>

<p align="center">
  Accept bKash, Nagad, Rocket, Upay, card and bank payments with one clean API.
  Create a payment, redirect the customer, verify the result — NagorikPay handles the rest.
</p>

<p align="center">
  <a href="https://nagorikpay.com"><img src="https://img.shields.io/badge/Website-nagorikpay.com-2ea44f?style=flat-square" alt="Website" /></a>
  <a href="https://nagorikpay.com/developers"><img src="https://img.shields.io/badge/Developer%20Docs-Read%20the%20docs-0969da?style=flat-square" alt="Developer Docs" /></a>
  <a href="https://nagorikpay.com/developers/docs"><img src="https://img.shields.io/badge/API-REST%20%2B%20JSON-f85149?style=flat-square" alt="API" /></a>
</p>

---

## About NagorikPay

NagorikPay is a payment automation platform for businesses in Bangladesh. Merchants receive payments directly from their customers through their own payment methods and channels, with invoicing, payment links, instant verification and reporting in one place.

- **Payment methods:** bKash, Nagad, Rocket, Upay, card and bank
- **Hosted checkout:** create a payment and redirect the customer to a secure payment page
- **Direct Payment API:** show a payment number, collect the customer's TrxID and verify the money
- **Invoices & payment links:** get paid without a website
- **Webhooks (IPN):** signed with HMAC-SHA256, with automatic retries
- **Sandbox:** test your integration before you touch real money

## Developer platform

| Resource | Link |
| --- | --- |
| Developer home | https://nagorikpay.com/developers |
| API reference | https://nagorikpay.com/developers/docs |
| Direct Payment API | https://nagorikpay.com/developers/direct-payment |
| Live API tester | https://nagorikpay.com/live-tester |

Integration guides are available for **PHP, Laravel, Node.js, Python, WordPress, WooCommerce, WHMCS and Android**.

## Quickstart

Create a payment and redirect the customer to the returned `payment_url`:

```bash
curl -X POST 'https://secure-pay.nagorikpay.com/api/payment/create' \
  -H 'API-KEY: YOUR_BRAND_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "amount": "100",
    "cus_name": "John Doe",
    "cus_email": "john@example.com",
    "success_url": "https://yoursite.com/success",
    "cancel_url": "https://yoursite.com/cancel",
    "webhook_url": "https://yoursite.com/webhook"
  }'
```

Then verify the payment server-to-server before fulfilling the order:

```bash
curl -X POST 'https://secure-pay.nagorikpay.com/api/transaction/verify' \
  -H 'API-KEY: YOUR_BRAND_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"transaction_id": "NP260107ABC123"}'
```

## Open-source modules

Official NagorikPay integration modules are published in this GitHub account, one repository per plugin.

| Module | Repository |
| --- | --- |
| WHMCS Payment Gateway | [nagorikpay-whmcs-module](https://github.com/nagorikpay/nagorikpay-whmcs-module) |

## Support

- Website: https://nagorikpay.com
- Email: support@nagorikpay.com
- Developer docs: https://nagorikpay.com/developers

---

<p align="center">
  <sub>NagorikPay — Payments, properly documented.</sub>
</p>
