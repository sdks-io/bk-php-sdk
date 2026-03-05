
# Network Info

## Structure

`NetworkInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `networks` | [`NetworkInfoNetwork[]`](../../doc/models/network-info-network.md) | Required | - | getNetworks(): array | setNetworks(array networks): void |

## Example (as XML)

```xml
<network-info>
  <network country="country2" id="id8" name="name8" logo="logo6" payment-method="payment-method4" status="approved">
    <mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
    </mcc-mnc-mappings>
  </network>
</network-info>
```

