
# Add Charge Schedule Request

*This model accepts additional fields of type Any.*

## Structure

`AddChargeScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `float` | Required | - |
| `lon` | `float` | Required | - |
| `id` | `int` | Required | - |
| `days_of_week` | `str` | Optional | - |
| `start_enabled` | `bool` | Optional | - |
| `start_time` | `int` | Optional | - |
| `end_enabled` | `bool` | Optional | - |
| `end_time` | `int` | Optional | - |
| `one_time` | `bool` | Optional | - |
| `enabled` | `bool` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "lat": 196.62,
  "lon": 29.72,
  "id": 190,
  "days_of_week": "days_of_week8",
  "start_enabled": false,
  "start_time": 214,
  "end_enabled": false,
  "end_time": 174,
  "enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

