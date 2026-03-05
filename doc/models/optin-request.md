
# Optin Request

'optin' Request - General Parameters

## Structure

`OptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `string` | Required | Two-letter country code in ISO 3166-1 alpha-2 format (e.g., `US`, `GB`, `DE`).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): string | setCountry(string country): void |
| `merchantConsumerId` | `string` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | getMerchantConsumerId(): string | setMerchantConsumerId(string merchantConsumerId): void |
| `merchantId` | `string` | Required | Boku assigned Merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRequestId` | `string` | Required | Merchant assigned unique request ID. Multiple requests received with the same `requestId` will be handled idempotently within the configured idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `optinType` | [`string(OptinTypeEnum)`](../../doc/models/optin-type-enum.md) | Required | Specifies which method to use to perform the opt-in. | getOptinType(): string | setOptinType(string optinType): void |
| `acceptNetworks` | [`?OptinAcceptNetworks`](../../doc/models/optin-accept-networks.md) | Optional | A container element that allows the merchant to restrict which networks are permitted for this request.<br><br>- If omitted, all networks enabled on the merchant account will be allowed.<br><br>- If specified, only the networks listed and enabled for the merchant will be permitted. | getAcceptNetworks(): ?OptinAcceptNetworks | setAcceptNetworks(?OptinAcceptNetworks acceptNetworks): void |
| `consumerIpAddress` | `?string` | Optional | IP address of the end user at the time of opt-in. Used to support fraud detection through internal risk assessments and partner-specific decisioning. Supports both IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `7`, *Maximum Length*: `39` | getConsumerIpAddress(): ?string | setConsumerIpAddress(?string consumerIpAddress): void |
| `hosted` | [`?OptinRequestHosted`](../../doc/models/optin-request-hosted.md) | Optional | Container for parameters required _**only**_ when `optin-type` is `hosted`. | getHosted(): ?OptinRequestHosted | setHosted(?OptinRequestHosted hosted): void |
| `merchantOptinId` | `?string` | Optional | Merchant assigned unique optin ID (only supported for hosted and otp optin types). _Optional. However, if provided, it must remain the same for idempotent requests._<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `msisdn` | `?string` | Optional | Consumer’s mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` | getMsisdn(): ?string | setMsisdn(?string msisdn): void |
| `notificationUrl` | `?string` | Optional | URL to which Boku will send a notification once the opt-in is ready for the `validate-optin` call.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getNotificationUrl(): ?string | setNotificationUrl(?string notificationUrl): void |
| `optinDescription` | `?string` | Optional | Describes the optin or product type associated with the request—for example, a free trial, subscription, or other merchant-defined context.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getOptinDescription(): ?string | setOptinDescription(?string optinDescription): void |
| `paymentMethod` | `?string` | Optional | The payment method selected by the consumer. Each wallet provider is represented as a distinct payment method. A full list of supported values is available upon request from your Boku integration team.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getPaymentMethod(): ?string | setPaymentMethod(?string paymentMethod): void |
| `sellerOfRecord` | [`?SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | getSellerOfRecord(): ?SellerOfRecord | setSellerOfRecord(?SellerOfRecord sellerOfRecord): void |
| `serviceName` | `?string` | Optional | Merchant assigned service name to display in the optin and verify device SMS messages. This field is only applicable when `optin-type` is `otp`.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `30` | getServiceName(): ?string | setServiceName(?string serviceName): void |
| `sourceCountry` | `?string` | Optional | Country where the operation is initiated (e.g., the storefront location), specified using the ISO 3166-1 alpha-2 country code format.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getSourceCountry(): ?string | setSourceCountry(?string sourceCountry): void |
| `terms` | [`?OptinTerms`](../../doc/models/optin-terms.md) | Optional | Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow. | getTerms(): ?OptinTerms | setTerms(?OptinTerms terms): void |

## Example (as XML)

```xml
<optin-request>
  <country>country4</country>
  <merchant-consumer-id>merchant-consumer-id4</merchant-consumer-id>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <optin-type>otp</optin-type>
  <hosted>
    <forward-url>https://merchant.com/redirect/2032405</forward-url>
    <qr-info></qr-info>
    <use-mobile-flow>false</use-mobile-flow>
  </hosted>
  <seller-of-record>
    <id>73tdolramou0m6jnqyb6pkk3</id>
  </seller-of-record>
  <terms>
    <optin-purpose>single-transaction</optin-purpose>
    <amount>12.34</amount>
    <currency>GBP</currency>
    <valid-through>2020-09-18T16:00:00</valid-through>
  </terms>
  <accept-networks>
    <network id="id8" mcc="mcc8" mnc="mnc0" name="name8"></network>
  </accept-networks>
  <consumer-ip-address>consumer-ip-address2</consumer-ip-address>
  <merchant-optin-id>merchant-optin-id4</merchant-optin-id>
  <msisdn>msisdn0</msisdn>
</optin-request>
```

