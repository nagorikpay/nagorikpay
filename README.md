<p align="center">
  <img src="assets/logo.png" alt="NagorikPay" width="460" />
</p>

<h3 align="center">Online Payment Gateway of Bangladesh</h3>

<p align="center">
  Accept <b>bKash, Nagad, Rocket, Upay and bank</b> payments with one clean API.<br />
  Create a payment, redirect the customer, verify the result — NagorikPay handles the rest.
</p>

<p align="center">
  <a href="https://nagorikpay.com"><img src="https://img.shields.io/badge/Website-nagorikpay.com-2ea44f?style=for-the-badge" alt="Website" /></a>
  <a href="https://nagorikpay.com/developers"><img src="https://img.shields.io/badge/Developer%20Docs-Read%20the%20docs-0969da?style=for-the-badge" alt="Developer Docs" /></a>
  <a href="https://nagorikpay.com/developers/docs"><img src="https://img.shields.io/badge/API-REST%20%2B%20JSON-f85149?style=for-the-badge" alt="API" /></a>
  <a href="https://nagorikpay.com/live-tester"><img src="https://img.shields.io/badge/Live%20API%20Tester-Try%20it-orange?style=for-the-badge" alt="Live API Tester" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/bKash-Pink-e2136e?style=flat-square" alt="bKash" />
  <img src="https://img.shields.io/badge/Nagad-Orange-f6921e?style=flat-square" alt="Nagad" />
  <img src="https://img.shields.io/badge/Rocket-Purple-8c3494?style=flat-square" alt="Rocket" />
  <img src="https://img.shields.io/badge/Upay-Yellow-ffc20e?style=flat-square" alt="Upay" />
  <img src="https://img.shields.io/badge/Bank-Transfer-2ea44f?style=flat-square" alt="Bank" />
</p>

---

## About NagorikPay

NagorikPay is a payment automation platform for businesses in Bangladesh. Merchants receive payments directly from their customers through their own payment methods and channels, with invoicing, payment links, instant verification and reporting in one place.

| Feature | What it does |
| --- | --- |
| Hosted checkout | Create a payment and redirect the customer to a secure payment page |
| Direct Payment API | Show a payment number, collect the customer's TrxID and verify the money |
| Invoices & payment links | Get paid without a website — generate a link and share it |
| Webhooks (IPN) | Signed with HMAC-SHA256, with automatic retries |
| Sandbox | Test your integration before you touch real money |
| Reporting | Live transaction reports and reconciliation in the merchant panel |

## How it works

```mermaid
sequenceDiagram
    participant C as Customer
    participant M as Merchant Website
    participant N as NagorikPay
    C->>M: Clicks Pay Now
    M->>N: POST /api/payment/create
    N-->>M: payment_url
    M-->>C: Redirect to NagorikPay checkout
    C->>N: Pays with bKash / Nagad / Rocket
    N-->>M: Webhook (HMAC-SHA256 signed)
    M->>N: POST /api/transaction/verify
    N-->>M: status: completed
    M-->>C: Order confirmed
```

1. **Create** — your server creates a payment and gets a `payment_url`.
2. **Pay** — the customer pays on the NagorikPay checkout page.
3. **Verify** — NagorikPay notifies your webhook; you confirm server-to-server before fulfilling the order.

## Developer platform

| Resource | Link |
| --- | --- |
| Developer home | https://nagorikpay.com/developers |
| API reference | https://nagorikpay.com/developers/docs |
| Direct Payment API | https://nagorikpay.com/developers/direct-payment |
| Live API tester | https://nagorikpay.com/live-tester |
| System status | https://nagorikpay.com/system-status |

Integration guides are available for **PHP, Laravel, Node.js, Python, WordPress, WooCommerce, WHMCS and Android**.

### API endpoints

| Method | Endpoint | What it does |
| --- | --- | --- |
| `POST` | `https://secure-pay.nagorikpay.com/api/payment/create` | Create a payment link, returns `payment_url` |
| `POST` | `https://secure-pay.nagorikpay.com/api/transaction/verify` | Verify a payment by `transaction_id` |
| `POST` | `https://api.nagorikpay.com/api/payment/create-request` | Direct API: create a payment-number request |
| `POST` | `https://api.nagorikpay.com/api/payment-submit-transaction` | Direct API: submit the customer's TrxID |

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

<details>
<summary><b>PHP example</b></summary>

```php
$curl = curl_init('https://secure-pay.nagorikpay.com/api/payment/create');
curl_setopt_array($curl, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_POSTFIELDS => json_encode([
        'amount'      => '100',
        'cus_name'    => 'John Doe',
        'cus_email'   => 'john@example.com',
        'success_url' => 'https://yoursite.com/success',
        'cancel_url'  => 'https://yoursite.com/cancel',
        'webhook_url' => 'https://yoursite.com/webhook',
    ]),
    CURLOPT_HTTPHEADER => [
        'API-KEY: YOUR_BRAND_KEY',
        'Content-Type: application/json',
    ],
]);
$response = json_decode(curl_exec($curl), true);
curl_close($curl);

if (!empty($response['payment_url'])) {
    header('Location: ' . $response['payment_url']);
    exit;
}
```

</details>

<details>
<summary><b>Webhook signature verification (PHP)</b></summary>

Every webhook is signed with HMAC-SHA256. Verify it before trusting the payload:

```php
$secret    = 'YOUR_WEBHOOK_SECRET_OR_API_KEY';
$timestamp = $_SERVER['HTTP_X_NAGORIKPAY_TIMESTAMP'] ?? '';
$given     = $_SERVER['HTTP_X_NAGORIKPAY_SIGNATURE'] ?? '';
$rawBody   = file_get_contents('php://input');

if ($timestamp === '' || abs(time() - (int) $timestamp) > 300 || $given === '') {
    http_response_code(401);
    exit('Invalid webhook');
}

$expected = 'sha256=' . hash_hmac('sha256', $timestamp . '.' . $rawBody, $secret);
if (!hash_equals($expected, $given)) {
    http_response_code(401);
    exit('Invalid signature');
}

http_response_code(200);
parse_str($rawBody, $payload);
// $payload['transactionId'], $payload['status'], $payload['paymentAmount']
```

</details>

## Open-source modules

Official NagorikPay integration modules are published in this GitHub account, one repository per plugin.

| Module | Platform | Repository |
| --- | --- | --- |
| WHMCS Payment Gateway | WHMCS | [nagorikpay-whmcs-module](https://github.com/nagorikpay/nagorikpay-whmcs-module) |
| SMM Panel Module 1 | SMM Panel | [smm-panel-module-1](https://github.com/nagorikpay/smm-panel-module-1) |
| SMM Panel Module 2 | SMM Panel | [smm-panel-module-2](https://github.com/nagorikpay/smm-panel-module-2) |
| Sketchware Module | Android (Sketchware) | [nagorikpay-sketchware-module](https://github.com/nagorikpay/nagorikpay-sketchware-module) |
| WordPress / WooCommerce Module | WordPress | [nagorikpay-wordpress-module](https://github.com/nagorikpay/nagorikpay-wordpress-module) |
| Laravel Package | Laravel | [nagorikpay-laravel](https://github.com/nagorikpay/nagorikpay-laravel) |
| Flutter Package | Flutter | [nagorikpay-flutter](https://github.com/nagorikpay/nagorikpay-flutter) |
| Android SDK | Android (Java) | [nagorikpay-android-sdk](https://github.com/nagorikpay/nagorikpay-android-sdk) |
| PHP SDK + Postman | PHP | [nagorikpay-php-sdk](https://github.com/nagorikpay/nagorikpay-php-sdk) |
| OpenCart Module | OpenCart | [nagorikpay-opencart](https://github.com/nagorikpay/nagorikpay-opencart) |
| Easy Digital Downloads | WordPress | [nagorikpay-edd](https://github.com/nagorikpay/nagorikpay-edd) |
| Dokan Module | WordPress / Dokan | [nagorikpay-dokan](https://github.com/nagorikpay/nagorikpay-dokan) |
| Perfex CRM Module | Perfex CRM | [nagorikpay-perfex](https://github.com/nagorikpay/nagorikpay-perfex) |
| Blesta Module | Blesta | [nagorikpay-blesta](https://github.com/nagorikpay/nagorikpay-blesta) |
| HostBill Module | HostBill | [nagorikpay-hostbill](https://github.com/nagorikpay/nagorikpay-hostbill) |
| ClientExec Module | ClientExec | [nagorikpay-clientexec](https://github.com/nagorikpay/nagorikpay-clientexec) |

More modules are on the way. Need a module for your platform? Contact support below.

## Why NagorikPay?

- **One API, every method** — bKash, Nagad, Rocket, Upay and bank behind a single integration
- **Direct settlement** — payments go directly between customer and merchant
- **Secure by design** — API-key authentication, HMAC-signed webhooks, server-to-server verification
- **Developer friendly** — REST + JSON, sandbox, live API tester and properly documented endpoints
- **No website? No problem** — invoices and payment links work anywhere

## Support

| Channel | Link |
| --- | --- |
| Website | https://nagorikpay.com |
| Email | support@nagorikpay.com |
| Developer docs | https://nagorikpay.com/developers |
| System status | https://nagorikpay.com/system-status |

---

<p align="center">
  <img src="assets/logo.png" alt="NagorikPay" width="220" /><br />
  <sub><b>NagorikPay</b> — Payments, properly documented. Made in Bangladesh.</sub>
</p>
