
# Optin Network

Specifies the set of networks to which the opt-in request is restricted.

## Structure

`OptinNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Unique identifier for the network. | getId(): ?string | setId(?string id): void |
| `mcc` | `?string` | Optional | Mobile country code (MCC) of the device, as defined by [ITU standards](http://en.wikipedia.org/wiki/Mobile_country_code). | getMcc(): ?string | setMcc(?string mcc): void |
| `mnc` | `?string` | Optional | Mobile network code (MNC) of the device. | getMnc(): ?string | setMnc(?string mnc): void |
| `name` | `?string` | Optional | Optional name for the network. Used only for debugging purposes; not stored or validated. | getName(): ?string | setName(?string name): void |

## Example (as XML)

```xml
<OptinNetwork id="id2" mcc="mcc2" mnc="mnc6" name="name2"></OptinNetwork>
```

