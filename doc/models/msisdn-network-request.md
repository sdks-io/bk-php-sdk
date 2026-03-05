
# Msisdn Network Request

## Structure

`MsisdnNetworkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): string | setCountry(string country): void |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `msisdn` | `string` | Required | Consumer's mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` | getMsisdn(): string | setMsisdn(string msisdn): void |

## Example (as XML)

```xml
<msisdn-network-request>
  <country>country2</country>
  <merchant-id>merchant-id4</merchant-id>
  <msisdn>msisdn8</msisdn>
</msisdn-network-request>
```

