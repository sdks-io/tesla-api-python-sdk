# Charging

Charging history, invoices, and session data

```python
charging_controller = client.charging
```

## Class Name

`ChargingController`

## Methods

* [Get Charging History](../../doc/controllers/charging.md#get-charging-history)
* [Get Charging Invoice](../../doc/controllers/charging.md#get-charging-invoice)
* [Get Charging Sessions](../../doc/controllers/charging.md#get-charging-sessions)


# Get Charging History

Returns the paginated charging history for the authenticated account.

```python
def get_charging_history(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ChargingHistoryResponse`](../../doc/models/charging-history-response.md).

## Example Usage

```python
result = charging_controller.get_charging_history()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Charging Invoice

Returns a charging invoice PDF for a charging session.

```python
def get_charging_invoice(self,
                        id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | Charging session invoice identifier |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
id = 'id0'

result = charging_controller.get_charging_invoice(id)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Charging Sessions

Returns charging session information. Only available for business fleet owners.

```python
def get_charging_sessions(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ChargingSessionsResponse`](../../doc/models/charging-sessions-response.md).

## Example Usage

```python
result = charging_controller.get_charging_sessions()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

