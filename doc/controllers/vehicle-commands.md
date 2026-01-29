# Vehicle Commands

```python
vehicle_commands_controller = client.vehicle_commands
```

## Class Name

`VehicleCommandsController`

## Methods

* [Actuate Trunk](../../doc/controllers/vehicle-commands.md#actuate-trunk)
* [Add Charge Schedule](../../doc/controllers/vehicle-commands.md#add-charge-schedule)
* [Add Precondition Schedule](../../doc/controllers/vehicle-commands.md#add-precondition-schedule)
* [Adjust Media Volume](../../doc/controllers/vehicle-commands.md#adjust-media-volume)
* [Start Climate Preconditioning](../../doc/controllers/vehicle-commands.md#start-climate-preconditioning)
* [Stop Climate Preconditioning](../../doc/controllers/vehicle-commands.md#stop-climate-preconditioning)
* [Cancel Software Update](../../doc/controllers/vehicle-commands.md#cancel-software-update)
* [Charge Max Range](../../doc/controllers/vehicle-commands.md#charge-max-range)
* [Open Charge Port Door](../../doc/controllers/vehicle-commands.md#open-charge-port-door)
* [Close Charge Port Door](../../doc/controllers/vehicle-commands.md#close-charge-port-door)
* [Charge Standard](../../doc/controllers/vehicle-commands.md#charge-standard)
* [Start Charging](../../doc/controllers/vehicle-commands.md#start-charging)
* [Stop Charging](../../doc/controllers/vehicle-commands.md#stop-charging)
* [Clear PIN to Drive Admin](../../doc/controllers/vehicle-commands.md#clear-pin-to-drive-admin)
* [Lock Doors](../../doc/controllers/vehicle-commands.md#lock-doors)
* [Unlock Doors](../../doc/controllers/vehicle-commands.md#unlock-doors)
* [Erase User Data](../../doc/controllers/vehicle-commands.md#erase-user-data)
* [Flash Lights](../../doc/controllers/vehicle-commands.md#flash-lights)
* [Enable or Disable Guest Mode](../../doc/controllers/vehicle-commands.md#enable-or-disable-guest-mode)
* [Honk Horn](../../doc/controllers/vehicle-commands.md#honk-horn)
* [Next Favorite Media Track](../../doc/controllers/vehicle-commands.md#next-favorite-media-track)


# Actuate Trunk

Controls the front or rear trunk

```python
def actuate_trunk(self,
                 vehicle_tag,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |
| `body` | [`ActuateTrunkRequest`](../../doc/models/actuate-trunk-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

body = ActuateTrunkRequest(
    which_trunk=WhichTrunk.FRONT
)

result = vehicle_commands_controller.actuate_trunk(
    vehicle_tag,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Add Charge Schedule

```python
def add_charge_schedule(self,
                       vehicle_tag,
                       body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |
| `body` | [`AddChargeScheduleRequest`](../../doc/models/add-charge-schedule-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

body = AddChargeScheduleRequest(
    lat=213.84,
    lon=209.06,
    id=120,
    enabled=False
)

result = vehicle_commands_controller.add_charge_schedule(
    vehicle_tag,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Add Precondition Schedule

```python
def add_precondition_schedule(self,
                             vehicle_tag,
                             body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |
| `body` | [`AddPreconditionScheduleRequest`](../../doc/models/add-precondition-schedule-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

body = AddPreconditionScheduleRequest(
    lat=213.84,
    lon=209.06,
    id=120,
    enabled=False
)

result = vehicle_commands_controller.add_precondition_schedule(
    vehicle_tag,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Adjust Media Volume

```python
def adjust_media_volume(self,
                       vehicle_tag,
                       body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |
| `body` | [`AdjustVolumeRequest`](../../doc/models/adjust-volume-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

body = AdjustVolumeRequest(
    volume=74
)

result = vehicle_commands_controller.adjust_media_volume(
    vehicle_tag,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Start Climate Preconditioning

```python
def start_climate_preconditioning(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.start_climate_preconditioning(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Stop Climate Preconditioning

```python
def stop_climate_preconditioning(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.stop_climate_preconditioning(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Cancel Software Update

```python
def cancel_software_update(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.cancel_software_update(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Charge Max Range

```python
def charge_max_range(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.charge_max_range(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Open Charge Port Door

```python
def open_charge_port_door(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.open_charge_port_door(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Close Charge Port Door

```python
def close_charge_port_door(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.close_charge_port_door(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Charge Standard

```python
def charge_standard(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.charge_standard(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Start Charging

```python
def start_charging(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.start_charging(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Stop Charging

```python
def stop_charging(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.stop_charging(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Clear PIN to Drive Admin

Deactivates PIN to Drive and resets the associated PIN for supported firmware versions.

```python
def clear_pin_to_drive_admin(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.clear_pin_to_drive_admin(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Lock Doors

```python
def lock_doors(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.lock_doors(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Unlock Doors

```python
def unlock_doors(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.unlock_doors(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Erase User Data

Erases user data from the vehicle UI. Requires Guest Mode.

```python
def erase_user_data(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.erase_user_data(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Flash Lights

Briefly flashes vehicle headlights.

```python
def flash_lights(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.flash_lights(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Enable or Disable Guest Mode

```python
def enable_or_disable_guest_mode(self,
                                vehicle_tag,
                                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_tag` | `str` | Template, Required | - |
| `body` | [`GuestModeRequest`](../../doc/models/guest-mode-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

body = GuestModeRequest(
    enable=False
)

result = vehicle_commands_controller.enable_or_disable_guest_mode(
    vehicle_tag,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Honk Horn

```python
def honk_horn(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.honk_horn(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Next Favorite Media Track

```python
def next_favorite_media_track(self,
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommandResponse`](../../doc/models/command-response.md).

## Example Usage

```python
vehicle_tag = 'vehicle_tag6'

result = vehicle_commands_controller.next_favorite_media_track(vehicle_tag)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

