
# Verify Device Request

'verify-device' Request - General Parameters

## Structure

`VerifyDeviceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `country` | `?string` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): ?string | setCountry(?string country): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getOptinId(): ?string | setOptinId(?string optinId): void |

## Example (as XML)

```xml
<verify-device-request>
  <merchant-id>merchant-id4</merchant-id>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <country>country0</country>
  <merchant-optin-id>merchant-optin-id2</merchant-optin-id>
  <optin-id>optin-id8</optin-id>
</verify-device-request>
```

