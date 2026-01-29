# Vehicles

```python
vehicles_controller = client.vehicles
```

## Class Name

`VehiclesController`

## Methods

* [List Vehicles](../../doc/controllers/vehicles.md#list-vehicles)
* [Get Vehicle](../../doc/controllers/vehicles.md#get-vehicle)
* [Mobile Enabled](../../doc/controllers/vehicles.md#mobile-enabled)
* [Nearby Charging Sites](../../doc/controllers/vehicles.md#nearby-charging-sites)
* [Vehicle Live Data](../../doc/controllers/vehicles.md#vehicle-live-data)
* [Wake up Vehicle](../../doc/controllers/vehicles.md#wake-up-vehicle)
* [Vehicle Specs](../../doc/controllers/vehicles.md#vehicle-specs)
* [Vehicle Options](../../doc/controllers/vehicles.md#vehicle-options)
* [Warranty Details](../../doc/controllers/vehicles.md#warranty-details)
* [Get Allowed Drivers for a Vehicle](../../doc/controllers/vehicles.md#get-allowed-drivers-for-a-vehicle)
* [Remove Driver Access From a Vehicle](../../doc/controllers/vehicles.md#remove-driver-access-from-a-vehicle)
* [Get Eligible Vehicle Subscriptions](../../doc/controllers/vehicles.md#get-eligible-vehicle-subscriptions)
* [Get Eligible Vehicle Upgrades](../../doc/controllers/vehicles.md#get-eligible-vehicle-upgrades)
* [Set Enterprise Payer Roles](../../doc/controllers/vehicles.md#set-enterprise-payer-roles)
* [Get Enterprise Roles for a Vehicle](../../doc/controllers/vehicles.md#get-enterprise-roles-for-a-vehicle)
* [Get Fleet Status for Vehicles](../../doc/controllers/vehicles.md#get-fleet-status-for-vehicles)
* [Create or Update Fleet Telemetry Configuration](../../doc/controllers/vehicles.md#create-or-update-fleet-telemetry-configuration)
* [Get Fleet Telemetry Configuration](../../doc/controllers/vehicles.md#get-fleet-telemetry-configuration)
* [Delete Fleet Telemetry Configuration](../../doc/controllers/vehicles.md#delete-fleet-telemetry-configuration)
* [Configure Fleet Telemetry Using Signed Jws Token](../../doc/controllers/vehicles.md#configure-fleet-telemetry-using-signed-jws-token)
* [Get Fleet Telemetry Errors for a Vehicle](../../doc/controllers/vehicles.md#get-fleet-telemetry-errors-for-a-vehicle)


# List Vehicles

```python
def list_vehicles(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1VehiclesResponse`](../../doc/models/api-1-vehicles-response.md).

## Example Usage

```python
result = vehicles_controller.list_vehicles()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Vehicle

```python
def get_vehicle(self,
               vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1VehiclesResponseGetVehicle`](../../doc/models/api-1-vehicles-response-get-vehicle.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.get_vehicle(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Mobile Enabled

```python
def mobile_enabled(self,
                  vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1VehiclesMobileEnabledResponse`](../../doc/models/api-1-vehicles-mobile-enabled-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.mobile_enabled(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Nearby Charging Sites

```python
def nearby_charging_sites(self,
                         vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1VehiclesNearbyChargingSitesResponse`](../../doc/models/api-1-vehicles-nearby-charging-sites-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.nearby_charging_sites(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Vehicle Live Data

```python
def vehicle_live_data(self,
                     vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SiteInfoResponse`](../../doc/models/site-info-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.vehicle_live_data(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Wake up Vehicle

```python
def wake_up_vehicle(self,
                   vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1VehiclesWakeUpResponse`](../../doc/models/api-1-vehicles-wake-up-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.wake_up_vehicle(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Vehicle Specs

```python
def vehicle_specs(self,
                 vin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SiteInfoResponse`](../../doc/models/site-info-response.md).

## Example Usage

```python
vin = 'vin6'

result = vehicles_controller.vehicle_specs(vin)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Vehicle Options

```python
def vehicle_options(self,
                   vin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Query, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1DxVehiclesOptionsResponse`](../../doc/models/api-1-dx-vehicles-options-response.md).

## Example Usage

```python
vin = 'vin6'

result = vehicles_controller.vehicle_options(vin)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Warranty Details

```python
def warranty_details(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Api1DxWarrantyDetailsResponse`](../../doc/models/api-1-dx-warranty-details-response.md).

## Example Usage

```python
result = vehicles_controller.warranty_details()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Allowed Drivers for a Vehicle

```python
def get_allowed_drivers_for_a_vehicle(self,
                                     vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`DriversResponse`](../../doc/models/drivers-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.get_allowed_drivers_for_a_vehicle(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Remove Driver Access From a Vehicle

```python
def remove_driver_access_from_a_vehicle(self,
                                       vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SimpleOkResponse`](../../doc/models/simple-ok-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.remove_driver_access_from_a_vehicle(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Eligible Vehicle Subscriptions

```python
def get_eligible_vehicle_subscriptions(self,
                                      vin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Query, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SiteInfoResponse`](../../doc/models/site-info-response.md).

## Example Usage

```python
vin = 'vin6'

result = vehicles_controller.get_eligible_vehicle_subscriptions(vin)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Eligible Vehicle Upgrades

```python
def get_eligible_vehicle_upgrades(self,
                                 vin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Query, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SiteInfoResponse`](../../doc/models/site-info-response.md).

## Example Usage

```python
vin = 'vin6'

result = vehicles_controller.get_eligible_vehicle_upgrades(vin)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Set Enterprise Payer Roles

```python
def set_enterprise_payer_roles(self,
                              vin,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Template, Required | - |
| `body` | [`EnterprisePayerRequest`](../../doc/models/enterprise-payer-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
vin = 'vin6'

body = EnterprisePayerRequest(
    role='role0'
)

result = vehicles_controller.set_enterprise_payer_roles(
    vin,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Enterprise Roles for a Vehicle

```python
def get_enterprise_roles_for_a_vehicle(self,
                                      vin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vin` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
vin = 'vin6'

result = vehicles_controller.get_enterprise_roles_for_a_vehicle(vin)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Fleet Status for Vehicles

```python
def get_fleet_status_for_vehicles(self,
                                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FleetStatusRequest`](../../doc/models/fleet-status-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
body = FleetStatusRequest()

result = vehicles_controller.get_fleet_status_for_vehicles(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Create or Update Fleet Telemetry Configuration

```python
def create_or_update_fleet_telemetry_configuration(self,
                                                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Any` | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
body = jsonpickle.decode('{"key1":"val1","key2":"val2"}')

result = vehicles_controller.create_or_update_fleet_telemetry_configuration(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Fleet Telemetry Configuration

```python
def get_fleet_telemetry_configuration(self,
                                     vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.get_fleet_telemetry_configuration(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Delete Fleet Telemetry Configuration

```python
def delete_fleet_telemetry_configuration(self,
                                        vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.delete_fleet_telemetry_configuration(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Configure Fleet Telemetry Using Signed Jws Token

```python
def configure_fleet_telemetry_using_signed_jws_token(self,
                                                    body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FleetTelemetryJwsRequest`](../../doc/models/fleet-telemetry-jws-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
body = FleetTelemetryJwsRequest()

result = vehicles_controller.configure_fleet_telemetry_using_signed_jws_token(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Fleet Telemetry Errors for a Vehicle

```python
def get_fleet_telemetry_errors_for_a_vehicle(self,
                                            vehicle_tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicles_controller.get_fleet_telemetry_errors_for_a_vehicle(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

