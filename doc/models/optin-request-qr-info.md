
# Optin Request Qr Info

Specifies the format and content of the QR code information returned for issuers that support QR-based processing.

## Structure

`OptinRequestQrInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`string(TypeEnum)`](../../doc/models/type-enum.md) | Required | - | getType(): string | setType(string type): void |

## Example (as XML)

```xml
<qr-info>
  <type>qr-content</type>
</qr-info>
```

