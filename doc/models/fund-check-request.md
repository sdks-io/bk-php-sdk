
# Fund Check Request

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

'fund-check' Request - General Parameters

## Structure

`FundCheckRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `float` | Required | Amount to be charged in the next charge request, against which the fund check is performed.<br><br>**Constraints**: `>= 0.001` | getAmount(): float | setAmount(float amount): void |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | getCurrency(): string | setCurrency(string currency): void |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | getOptinId(): ?string | setOptinId(?string optinId): void |

## Example (as XML)

```xml
<fund-check-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <amount>12.34</amount>
  <currency>GBP</currency>
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</fund-check-request>
```

