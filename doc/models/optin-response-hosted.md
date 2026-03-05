
# Optin Response Hosted

Provides information for proceeding with a hosted opt-in.

## Structure

`OptinResponseHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `optinUrl` | `string` | Required | Boku-provided URL for the opt-in UI presented to the consumer.<br><br>**Constraints**: *Maximum Length*: `2048` | getOptinUrl(): string | setOptinUrl(string optinUrl): void |
| `qrInfo` | [`?OptinResponseQrInfo`](../../doc/models/optin-response-qr-info.md) | Optional | - | getQrInfo(): ?OptinResponseQrInfo | setQrInfo(?OptinResponseQrInfo qrInfo): void |

## Example (as XML)

```xml
<hosted>
  <optin-url>https://www.issuer.com/optin/2032405</optin-url>
  <qr-info>
    <source>source2</source>
    <type>qr-content</type>
  </qr-info>
</hosted>
```

