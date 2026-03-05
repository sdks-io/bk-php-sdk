
# Optin State

Gives the state of the opt-in at the time this response was returned

## Structure

`OptinState`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): string | setCountry(string country): void |
| `optinStatus` | [`string(OptinStatusEnum)`](../../doc/models/optin-status-enum.md) | Required | Gives the status of the opt-in at the time this response was returned | getOptinStatus(): string | setOptinStatus(string optinStatus): void |
| `accountIdentifier` | `?string` | Optional | Free-text consumer account identifier provided by the payment provider. This value will be recognizable to the user and might not be unique.<br><br>**Constraints**: *Maximum Length*: `100` | getAccountIdentifier(): ?string | setAccountIdentifier(?string accountIdentifier): void |
| `issuerUniqueUserId` | `?string` | Optional | Unique user ID provided by the payment provider. This value could be an ID that is not recognizable to the user.<br><br>**Constraints**: *Maximum Length*: `255` | getIssuerUniqueUserId(): ?string | setIssuerUniqueUserId(?string issuerUniqueUserId): void |
| `msisdn` | `?string` | Optional | Consumer's mobile phone number. | getMsisdn(): ?string | setMsisdn(?string msisdn): void |
| `msisdnTail` | `?string` | Optional | Trailing digits of the consumer's mobile phone number. Useful if carrier does not allow storage of full MSISDN | getMsisdnTail(): ?string | setMsisdnTail(?string msisdnTail): void |
| `networkId` | `?string` | Optional | The internal network ID of the user, as declared in `network-info` -> `network[id]`<br><br>**Constraints**: *Maximum Length*: `10` | getNetworkId(): ?string | setNetworkId(?string networkId): void |

## Example (as XML)

```xml
<optin-state>
  <optin-status>pending-validate</optin-status>
  <country>GB</country>
  <network-id>gb-super</network-id>
  <account-identifier>te****st@boku.com</account-identifier>
  <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
  <msisdn>msisdn0</msisdn>
  <msisdn-tail>msisdn-tail2</msisdn-tail>
</optin-state>
```

