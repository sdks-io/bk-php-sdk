
# Charge Plus Optin Response

## Structure

`ChargePlusOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | getMerchantId(): string | setMerchantId(string merchantId): void |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | getMerchantRequestId(): string | setMerchantRequestId(string merchantRequestId): void |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Maximum Length*: `128` | getMerchantTransactionId(): string | setMerchantTransactionId(string merchantTransactionId): void |
| `paymentMethod` | `string` | Required | The payment method selected<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getPaymentMethod(): string | setPaymentMethod(string paymentMethod): void |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | getResult(): Result | setResult(Result result): void |
| `bankId` | `?string` | Optional | The Boku Bank ID selected by the consumer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getBankId(): ?string | setBankId(?string bankId): void |
| `chargeId` | `?string` | Optional | Boku-generated unique ID for the charge.<br>If null, no charge was created, e.g. because the request was rejected.<br><br>**Constraints**: *Maximum Length*: `24` | getChargeId(): ?string | setChargeId(?string chargeId): void |
| `chargeStatus` | [`?string(ChargeStatusEnum)`](../../doc/models/charge-status-enum.md) | Optional | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | getChargeStatus(): ?string | setChargeStatus(?string chargeStatus): void |
| `country` | `?string` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | getCountry(): ?string | setCountry(?string country): void |
| `hosted` | [`?ChargePlusOptinResponseHosted`](../../doc/models/charge-plus-optin-response-hosted.md) | Optional | - | getHosted(): ?ChargePlusOptinResponseHosted | setHosted(?ChargePlusOptinResponseHosted hosted): void |
| `merchantData` | `?string` | Optional | Merchant-supplied metadata | getMerchantData(): ?string | setMerchantData(?string merchantData): void |
| `optinId` | `?string` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | getOptinId(): ?string | setOptinId(?string optinId): void |
| `optinState` | [`?OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | getOptinState(): ?OptinState | setOptinState(?OptinState optinState): void |
| `sellerOfRecord` | [`?SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | getSellerOfRecord(): ?SellerOfRecord | setSellerOfRecord(?SellerOfRecord sellerOfRecord): void |
| `timestamp` | `?string` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | getTimestamp(): ?string | setTimestamp(?string timestamp): void |

## Example (as XML)

```xml
<charge-plus-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <timestamp>2020-10-06 21:22:01</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1602044513536</merchant-request-id>
  <merchant-transaction-id>1602044514238</merchant-transaction-id>
  <charge-id>6n2nmozqd4s0y485gh711o2z</charge-id>
  <charge-status>in-progress</charge-status>
  <country>GB</country>
  <payment-method>superwallet</payment-method>
  <hosted>
    <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  </hosted>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>pending-validate</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
  </optin-state>
  <bank-id>bank-id6</bank-id>
</charge-plus-optin-response>
```

