
# Query Optin Request

'query-optin' Request - General Elements

## Structure

`QueryOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID. | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | getOptinId(): ?string | setOptinId(?string optinId): void |

## Example (as XML)

```xml
<query-optin-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <merchant-optin-id>merchant-optin-id6</merchant-optin-id>
</query-optin-request>
```

