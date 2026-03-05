
# Account Profile Selector

Account Profile Selector - General elements

## Structure

`AccountProfileSelector`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `acr` | `?string` | Optional | Issuer's charge token. | getAcr(): ?string | setAcr(?string acr): void |
| `merchantOptinId` | `?string` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getMerchantOptinId(): ?string | setMerchantOptinId(?string merchantOptinId): void |
| `msisdn` | `?string` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number | getMsisdn(): ?string | setMsisdn(?string msisdn): void |
| `networkId` | `?string` | Optional | Carrier payment method's Network ID. | getNetworkId(): ?string | setNetworkId(?string networkId): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID. | getOptinId(): ?string | setOptinId(?string optinId): void |

## Example (as XML)

```xml
<AccountProfileSelector optin-id="FAHVkwAAABNDTgAAAAAAAA" msisdn="15555551212" acr="" network-id="my-network">
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</AccountProfileSelector>
```

