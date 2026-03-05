
# Send Sms

Describes an SMS to be sent from the client device.

## Structure

`SendSms`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `destination` | `?string` | Optional | Destination address (short-code or phone number) to send the message to | getDestination(): ?string | setDestination(?string destination): void |
| `value` | `?string` | Optional | Body of the message to be sent, containing placeholders that must be replaced before using | getValue(): ?string | setValue(?string value): void |

## Example (as XML)

```xml
<SendSms destination="destination4">
  <value>value2</value>
</SendSms>
```

