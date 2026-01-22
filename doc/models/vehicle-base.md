
# Vehicle Base

*This model accepts additional fields of type Any.*

## Structure

`VehicleBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `int` | Optional | - |
| `vehicle_id` | `int` | Optional | - |
| `vin` | `str` | Optional | - |
| `display_name` | `str` | Optional | - |
| `access_type` | `str` | Optional | - |
| `state` | `str` | Optional | - |
| `in_service` | `bool` | Optional | - |
| `calendar_enabled` | `bool` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": 126,
  "vehicle_id": 120,
  "vin": "vin8",
  "display_name": "display_name4",
  "access_type": "access_type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

