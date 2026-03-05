
# Query Refund Request

'query-refund' Request

## Structure

`QueryRefundRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code within which to search for refunds.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): string | setCountry(string country): void |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRefundId` | `?string` | Optional | The merchant-refund-id of the original refund-charge-request.<br><br>Can match multiple transactions<br><br>Required if refund-id is not provided.  Do not include if refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` | getMerchantRefundId(): ?string | setMerchantRefundId(?string merchantRefundId): void |
| `refundId` | `?string` | Optional | The refund-id returned from the original refund-charge-response.<br><br>Will match only a single transaction.<br><br>Required if merchant-refund-id is not provided.  Do not include if merchant-refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24` | getRefundId(): ?string | setRefundId(?string refundId): void |

## Example (as XML)

```xml
<query-refund-request>
  <country>GB</country>
  <merchant-id>gatewaymerchant</merchant-id>
  <refund-id>875661634570289152</refund-id>
  <merchant-refund-id>merchant-refund-id0</merchant-refund-id>
</query-refund-request>
```

