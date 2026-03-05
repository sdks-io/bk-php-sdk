
# Network Info Network

## Structure

`NetworkInfoNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `logo` | `?string` | Optional | - | getLogo(): ?string | setLogo(?string logo): void |
| `mccMncMappings` | [`?(MccMncMapping[])`](../../doc/models/mcc-mnc-mapping.md) | Optional | - | getMccMncMappings(): ?array | setMccMncMappings(?array mccMncMappings): void |
| `paymentMethod` | `?string` | Optional | - | getPaymentMethod(): ?string | setPaymentMethod(?string paymentMethod): void |
| `status` | [`?string(StatusEnum)`](../../doc/models/status-enum.md) | Optional | - | getStatus(): ?string | setStatus(?string status): void |

## Example (as XML)

```xml
<NetworkInfoNetwork country="country4" id="id0" name="name0" logo="logo4" payment-method="payment-method2" status="pending">
  <mcc-mnc-mappings>
    <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
  </mcc-mnc-mappings>
</NetworkInfoNetwork>
```

