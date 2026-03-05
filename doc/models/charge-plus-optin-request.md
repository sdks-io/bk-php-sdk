
# Charge Plus Optin Request

'charge-plus-optin' Request - General Parameters

## Structure

`ChargePlusOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chargeType` | `string` | Required, Constant | Type of charge<br><br>**Value**: `'hosted'` | getChargeType(): string | setChargeType(string chargeType): void |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): string | setCountry(string country): void |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | getCurrency(): string | setCurrency(string currency): void |
| `hosted` | [`ChargePlusOptinRequestHosted`](../../doc/models/charge-plus-optin-request-hosted.md) | Required | - | getHosted(): ChargePlusOptinRequestHosted | setHosted(ChargePlusOptinRequestHosted hosted): void |
| `merchantConsumerId` | `string` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | getMerchantConsumerId(): string | setMerchantConsumerId(string merchantConsumerId): void |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantItemDescription` | `string` | Required | A description of the purchased item.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantItemDescription(): string | setMerchantItemDescription(string merchantItemDescription): void |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantTransactionId(): string | setMerchantTransactionId(string merchantTransactionId): void |
| `notificationUrl` | `string` | Required | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getNotificationUrl(): string | setNotificationUrl(string notificationUrl): void |
| `paymentMethod` | `string` | Required | The payment method selected by the consumer.<br><br>Each wallet provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getPaymentMethod(): string | setPaymentMethod(string paymentMethod): void |
| `totalAmount` | `float` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | getTotalAmount(): float | setTotalAmount(float totalAmount): void |
| `bankId` | `?string` | Optional | The Boku Bank ID selected by the consumer.<br><br>_***Note: This field is required only for specific payment issuers. Please contact your Integration Manager to confirm whether it's needed for your integration.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getBankId(): ?string | setBankId(?string bankId): void |
| `consumerIpAddress` | `?string` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` | getConsumerIpAddress(): ?string | setConsumerIpAddress(?string consumerIpAddress): void |
| `consumerTransactionData` | `?array<string,string>` | Optional | - | getConsumerTransactionData(): ?array | setConsumerTransactionData(?array consumerTransactionData): void |
| `merchantData` | `?string` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge-plus-optin' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | getMerchantData(): ?string | setMerchantData(?string merchantData): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `optinTerms` | [`?OptinTerms`](../../doc/models/optin-terms.md) | Optional | Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow. | getOptinTerms(): ?OptinTerms | setOptinTerms(?OptinTerms optinTerms): void |
| `sellerOfRecord` | [`?SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | getSellerOfRecord(): ?SellerOfRecord | setSellerOfRecord(?SellerOfRecord sellerOfRecord): void |
| `sourceCountry` | `?string` | Optional | - | getSourceCountry(): ?string | setSourceCountry(?string sourceCountry): void |
| `timeout` | [`?Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | getTimeout(): ?Timeout | setTimeout(?Timeout timeout): void |

## Example (as XML)

```xml
<charge-plus-optin-request>
  <charge-type>hosted</charge-type>
  <country>country4</country>
  <currency>currency0</currency>
  <hosted>
    <forward-url>https://www.boku.com/forward</forward-url>
    <use-mobile-flow>false</use-mobile-flow>
  </hosted>
  <merchant-consumer-id>merchant-consumer-id4</merchant-consumer-id>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-item-description>merchant-item-description4</merchant-item-description>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <merchant-transaction-id>merchant-transaction-id4</merchant-transaction-id>
  <notification-url>notification-url6</notification-url>
  <payment-method>payment-method2</payment-method>
  <total-amount>10.82</total-amount>
  <terms>
    <optin-purpose>single-transaction</optin-purpose>
    <amount>12.34</amount>
    <currency>GBP</currency>
    <valid-through>2020-09-18T16:00:00</valid-through>
  </terms>
  <seller-of-record>
    <id>73tdolramou0m6jnqyb6pkk3</id>
  </seller-of-record>
  <timeout after="10000"></timeout>
  <bank-id>bank-id0</bank-id>
  <consumer-ip-address>consumer-ip-address8</consumer-ip-address>
  <consumer-transaction-data>
    <key0>consumer-transaction-data1</key0>
  </consumer-transaction-data>
  <merchant-data>merchant-data4</merchant-data>
  <merchant-optin-id>merchant-optin-id4</merchant-optin-id>
</charge-plus-optin-request>
```

