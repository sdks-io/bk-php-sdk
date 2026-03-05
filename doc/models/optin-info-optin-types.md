
# Optin Info Optin Types

Container element for each of the individual optin-type specific elements

## Structure

`OptinInfoOptinTypes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `carrierGw` | [`?CarrierGw`](../../doc/models/carrier-gw.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates that this network supports some kind of "carrier gateway" based opt-in verification, and gives instructions on how to do so. | getCarrierGw(): ?CarrierGw | setCarrierGw(?CarrierGw carrierGw): void |
| `hosted` | `?array` | Optional | Indicates that this network supports hosted opt-in verification. | getHosted(): ?array | setHosted(?array hosted): void |
| `otp` | `?array` | Optional | Indicates that this network supports OTP based opt-in verification. Element contents reserved for future metadata relating to this opt-in method. | getOtp(): ?array | setOtp(?array otp): void |
| `silentMo` | [`?SilentMo`](../../doc/models/silent-mo.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates that this network supports "silent MO" based opt-in verification, and gives instructions on the MO to send. | getSilentMo(): ?SilentMo | setSilentMo(?SilentMo silentMo): void |

## Example (as XML)

```xml
<optin-types>
  <carrier-gw>
    <client-call url="url0" method="GET"></client-call>
  </carrier-gw>
  <hosted>
    <key1>val1</key1>
    <key2>val2</key2>
  </hosted>
  <otp>
    <key1>val1</key1>
    <key2>val2</key2>
  </otp>
  <silent-mo>
    <send-sms destination="destination6">
      <value>value0</value>
    </send-sms>
  </silent-mo>
</optin-types>
```

