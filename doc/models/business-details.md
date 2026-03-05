
# Business Details

Container element for business details

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `businessAddress` | `string` | Required | Address of this business. Please provide full address details<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getBusinessAddress(): string | setBusinessAddress(string businessAddress): void |
| `businessContactNumber` | `string` | Required | Contact phone number of this business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `20` | getBusinessContactNumber(): string | setBusinessContactNumber(string businessContactNumber): void |
| `businessContactPerson` | `string` | Required | Full name of point of contact for this business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | getBusinessContactPerson(): string | setBusinessContactPerson(string businessContactPerson): void |
| `businessLegalName` | `string` | Required | Legal name of business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | getBusinessLegalName(): string | setBusinessLegalName(string businessLegalName): void |
| `businessRegistrationNumber` | `string` | Required | A unique identifier and may be either a state tax ID number or a registered identification number<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getBusinessRegistrationNumber(): string | setBusinessRegistrationNumber(string businessRegistrationNumber): void |
| `doingBusinessAs` | `string` | Required | The name under which the business operates<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | getDoingBusinessAs(): string | setDoingBusinessAs(string doingBusinessAs): void |
| `merchantCategoryCode` | `string` | Required | 4 digit number used by to classify business by market segment<br><br>**Constraints**: *Maximum Length*: `4`, *Pattern*: `[\d]{4}` | getMerchantCategoryCode(): string | setMerchantCategoryCode(string merchantCategoryCode): void |
| `businessCategory` | `?string` | Optional | Category of business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | getBusinessCategory(): ?string | setBusinessCategory(?string businessCategory): void |
| `businessUrl` | `?string` | Optional | Business website url<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | getBusinessUrl(): ?string | setBusinessUrl(?string businessUrl): void |

## Example (as XML)

```xml
<business-details>
  <business-address>business-address4</business-address>
  <business-contact-number>business-contact-number0</business-contact-number>
  <business-contact-person>business-contact-person0</business-contact-person>
  <business-legal-name>business-legal-name2</business-legal-name>
  <business-registration-number>business-registration-number8</business-registration-number>
  <doing-business-as>doing-business-as0</doing-business-as>
  <merchant-category-code>merchant-category-code4</merchant-category-code>
  <business-category>business-category4</business-category>
  <business-url>business-url8</business-url>
</business-details>
```

