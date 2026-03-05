
# Confirm Verify Device Response

'confirm-verify-device' Response - General Elements

## Structure

`ConfirmVerifyDeviceResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | getResult(): Result | setResult(Result result): void |
| `merchantId` | `?string` | Optional | Boku-assigned merchant ID. Provided if result.status == OK. | getMerchantId(): ?string | setMerchantId(?string merchantId): void |
| `merchantRequestId` | `?string` | Optional | Merchant-assigned request ID. | getMerchantRequestId(): ?string | setMerchantRequestId(?string merchantRequestId): void |
| `optinId` | `?string` | Optional | Boku-assigned consumer opt-in ID. Provided if result.status == OK. | getOptinId(): ?string | setOptinId(?string optinId): void |
| `verifySessionId` | `?int` | Optional | Boku-assigned device verification session ID. Provided if result.status == OK. | getVerifySessionId(): ?int | setVerifySessionId(?int verifySessionId): void |

## Example (as XML)

```xml
<confirm-verify-device-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <merchant-id>merchant-id8</merchant-id>
  <merchant-request-id>merchant-request-id4</merchant-request-id>
  <optin-id>optin-id6</optin-id>
  <verify-session-id>22</verify-session-id>
</confirm-verify-device-response>
```

