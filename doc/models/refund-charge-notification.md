
# Refund Charge Notification

## Structure

`RefundChargeNotification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `send` | `bool` | Required | Flag to indicate if a notification should be sent for this refund.<br><br>**Default**: `false` | getSend(): bool | setSend(bool send): void |
| `url` | `?string` | Optional | Supplies the URL for Boku to send a notification once the refund is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2147483647` | getUrl(): ?string | setUrl(?string url): void |

## Example (as XML)

```xml
<notification send="true" url="https://www.boku.com/notify"></notification>
```

