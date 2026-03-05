
# Optin Response Qr Info

## Structure

`OptinResponseQrInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `source` | `string` | Required | - | getSource(): string | setSource(string source): void |
| `type` | [`string(TypeEnum)`](../../doc/models/type-enum.md) | Required | - | getType(): string | setType(string type): void |

## Example (as XML)

```xml
<qr-info>
  <source>source4</source>
  <type>qr-content</type>
</qr-info>
```

