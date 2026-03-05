
# Refund Charge Request

'refund-charge' Request - General Parameters

## Structure

`RefundChargeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chargeId` | `string` | Required | ID of the charge being refunded<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getChargeId(): string | setChargeId(string chargeId): void |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRefundId` | `string` | Required | Merchant-assigned refund ID<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` | getMerchantRefundId(): string | setMerchantRefundId(string merchantRefundId): void |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `reasonCode` | `int` | Required | [Boku refund reason code](page:refund-reason-codes)<br><br>**Constraints**: `>= 1`, `<= 100` | getReasonCode(): int | setReasonCode(int reasonCode): void |
| `country` | `?string` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): ?string | setCountry(?string country): void |
| `currency` | `?string` | Optional | ISO 4217 three-letter currency code<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | getCurrency(): ?string | setCurrency(?string currency): void |
| `notification` | [`?RefundChargeNotification`](../../doc/models/refund-charge-notification.md) | Optional | - | getNotification(): ?RefundChargeNotification | setNotification(?RefundChargeNotification notification): void |
| `refundAmount` | `?float` | Optional | Refund amount. Defaults to the original charge request's total-amount.<br><br>**Constraints**: `>= 0.001` | getRefundAmount(): ?float | setRefundAmount(?float refundAmount): void |
| `settlement` | [`?Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | getSettlement(): ?Settlement | setSettlement(?Settlement settlement): void |
| `skipRetry` | `?bool` | Optional | Flag to indicate if Boku automated retry logic should be skipped for this refund.<br><br>**Default**: `false` | getSkipRetry(): ?bool | setSkipRetry(?bool skipRetry): void |
| `timeout` | [`?Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | getTimeout(): ?Timeout | setTimeout(?Timeout timeout): void |

## Example (as XML)

```xml
<refund-charge-request>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002009</merchant-request-id>
  <merchant-refund-id>1002005</merchant-refund-id>
  <reason-code>20</reason-code>
  <skip-retry>true</skip-retry>
  <notification send="true" url="https://www.boku.com/notify"></notification>
  <country>country4</country>
  <currency>currency0</currency>
  <refund-amount>230.88</refund-amount>
  <settlement>
    <account-id>account-id2</account-id>
    <currency>currency2</currency>
    <exchange-rate>221.16</exchange-rate>
    <gross-merchant-amount>26.12</gross-merchant-amount>
  </settlement>
</refund-charge-request>
```

