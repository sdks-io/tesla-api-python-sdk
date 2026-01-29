# User

User account and settings endpoints

```python
user_controller = client.user
```

## Class Name

`UserController`

## Methods

* [Get Custom Feature Flags for a User](../../doc/controllers/user.md#get-custom-feature-flags-for-a-user)
* [Get Summary of a User S Account](../../doc/controllers/user.md#get-summary-of-a-user-s-account)
* [Get Active Orders for a User](../../doc/controllers/user.md#get-active-orders-for-a-user)
* [Get User S Region and Fleet Api Base Url](../../doc/controllers/user.md#get-user-s-region-and-fleet-api-base-url)


# Get Custom Feature Flags for a User

```python
def get_custom_feature_flags_for_a_user(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`BackupResponse`](../../doc/models/backup-response.md).

## Example Usage

```python
result = user_controller.get_custom_feature_flags_for_a_user()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Summary of a User S Account

```python
def get_summary_of_a_user_s_account(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`MeResponse`](../../doc/models/me-response.md).

## Example Usage

```python
result = user_controller.get_summary_of_a_user_s_account()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get Active Orders for a User

```python
def get_active_orders_for_a_user(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`OrdersResponse`](../../doc/models/orders-response.md).

## Example Usage

```python
result = user_controller.get_active_orders_for_a_user()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```


# Get User S Region and Fleet Api Base Url

```python
def get_user_s_region_and_fleet_api_base_url(self)
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RegionResponse`](../../doc/models/region-response.md).

## Example Usage

```python
result = user_controller.get_user_s_region_and_fleet_api_base_url()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

