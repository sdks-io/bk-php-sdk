
# Forex Response

## Structure

`ForexResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | getResult(): Result | setResult(Result result): void |
| `exchangeRate` | `?float` | Optional | Latest available foreign exchange rate between source and destination currency. | getExchangeRate(): ?float | setExchangeRate(?float exchangeRate): void |
| `from` | `?string` | Optional | Source ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | getFrom(): ?string | setFrom(?string from): void |
| `to` | `?string` | Optional | Destination ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | getTo(): ?string | setTo(?string to): void |

## Example (as XML)

```xml
<forex-response>
  <merchant-id>merchant-id4</merchant-id>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <exchange-rate>225.08</exchange-rate>
  <from>from4</from>
  <to>to8</to>
</forex-response>
```

