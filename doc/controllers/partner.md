# Partner

Partner account and telemetry endpoints

```python
partner_controller = client.partner
```

## Class Name

`PartnerController`

## Methods

* [Get VINs With Fleet Telemetry Errors](../../doc/controllers/partner.md#get-vins-with-fleet-telemetry-errors)
* [Get Recent Fleet Telemetry Errors](../../doc/controllers/partner.md#get-recent-fleet-telemetry-errors)
* [Get Public Key for a Domain](../../doc/controllers/partner.md#get-public-key-for-a-domain)
* [Register a Partner Account](../../doc/controllers/partner.md#register-a-partner-account)


# Get VINs With Fleet Telemetry Errors

```python
def get_vins_with_fleet_telemetry_errors(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`BackupResponse`](../../doc/models/backup-response.md).

## Example Usage

```python
result = partner_controller.get_vins_with_fleet_telemetry_errors()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Recent Fleet Telemetry Errors

```python
def get_recent_fleet_telemetry_errors(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`FleetTelemetryErrorsResponse`](../../doc/models/fleet-telemetry-errors-response.md).

## Example Usage

```python
result = partner_controller.get_recent_fleet_telemetry_errors()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Public Key for a Domain

```python
def get_public_key_for_a_domain(self,
                               domain)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `str` | Query, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PublicKeyResponse`](../../doc/models/public-key-response.md).

## Example Usage

```python
domain = 'domain6'

result = partner_controller.get_public_key_for_a_domain(domain)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Register a Partner Account

```python
def register_a_partner_account(self,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterPartnerRequest`](../../doc/models/register-partner-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RegisterPartnerResponse`](../../doc/models/register-partner-response.md).

## Example Usage

```python
body = RegisterPartnerRequest(
    domain='domain.com'
)

result = partner_controller.register_a_partner_account(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

