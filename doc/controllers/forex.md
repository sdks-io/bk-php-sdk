# Forex

```php
$forexController = $client->getForexController();
```

## Class Name

`ForexController`


# Forex

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'forex' request retrieves the latest foreign exchange rate for a given source and destination currency. Boku's foreign exchange rates are daily average mid-point rates and are updated every 24 hours.

```php
function forex(ForexRequest $body): ForexResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForexRequest`](../../doc/models/forex-request.md) | Body, Required | - |

## Response Type

[`ForexResponse`](../../doc/models/forex-response.md)

## Example Usage

```php
$body = ForexRequestBuilder::init(
    'EUR',
    'gatewaymerchant',
    'GBP'
)->build();

$forexController = $client->getForexController();

try {
    $result = $forexController->forex($body);
    echo 'ForexResponse:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

## Example Response *(as XML)*

```xml
<forex-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <from>EUR</from>
  <to>GBP</to>
  <exchange-rate>0.853731</exchange-rate>
  <merchant-id>gatewaymerchant</merchant-id>
</forex-response>
```

