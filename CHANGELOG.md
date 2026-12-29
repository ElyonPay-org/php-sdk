# Changelog

## 1.2.1

- Published on Packagist: `composer require elyonpay/php-sdk` now works without adding the
  GitHub repository to `repositories`.
- `composer.json`: the support links point to `ElyonPay-org/php-sdk` (the issues link led to a
  repository that does not exist). No code change.

## 1.2.0

- `declareShipment()` and `listShipments()`: declare the parcel of a paid sale
  (`POST /transactions/{uuid}/shipments`). The tracking goes into the sale's delivery file,
  the evidence shown when a customer disputes the payment; it does not release a payout held
  until delivery. Repeating a declaration is safe and only fills in empty fields. Refusals carry
  a stable code in `ApiException::getErrorCode()`.

## 1.1.0

- **API key authentication**: `new Client(['api_key' => 'pk_live_egt_...'])`. No login, no
  token to cache; a `401` is not retried. The email + password login keeps working.
- **Webhooks**: `Webhook::parse()` reads a notification (event, delivery id, attempt,
  transaction uuid). The body is unsigned: always confirm with `getTransaction()`.
- `createPaymentLink()` accepts `customer.phone` in place of `msisdn`; `webhook`,
  `external_id`, `customer`, `onbehalfof` and `fees` are passed through.
- API errors shaped `{"message": ...}` (string or list) now surface their message.
- `timeout` option for the default cURL client.
- `listTransactions()` is deprecated: the API serves no list to integrations.
- `PREPARATION` and `DELIVERING` (delivery in progress, after `PENDING`) are **paid** states.

## 1.0.1

- `PENDING` (and its future name `WAITING_FOR_DELIVERY`) is a **paid** state.

## 1.0.0

- First release: payment link, transaction lookup, status mapping.
