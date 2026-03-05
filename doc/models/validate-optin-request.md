
# Validate Optin Request

'validate-optin' Request - General Parameters

## Structure

`ValidateOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `optinType` | [`string(OptinTypeEnum)`](../../doc/models/optin-type-enum.md) | Required | Specifies which method to use to perform the opt-in. | getOptinType(): string | setOptinType(string optinType): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getOptinId(): ?string | setOptinId(?string optinId): void |
| `optinRequestId` | `?string` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in request.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getOptinRequestId(): ?string | setOptinRequestId(?string optinRequestId): void |
| `otp` | `?string` | Optional | **Required if optin-type == OTP**.<br><br>One-time PIN entered by consumer. This parameter has a minimum size of 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` | getOtp(): ?string | setOtp(?string otp): void |
| `timeout` | [`?Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | getTimeout(): ?Timeout | setTimeout(?Timeout timeout): void |

## Example (as XML)

```xml
<validate-optin-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>2032405</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-type>hosted</optin-type>
  <merchant-optin-id>merchant-optin-id0</merchant-optin-id>
  <optin-request-id>optin-request-id0</optin-request-id>
  <otp>otp2</otp>
  <timeout></timeout>
</validate-optin-request>
```

