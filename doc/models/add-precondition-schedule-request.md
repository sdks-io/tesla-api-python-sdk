
# Add Precondition Schedule Request

*This model accepts additional fields of type Any.*

## Structure

`AddPreconditionScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `float` | Required | - |
| `lon` | `float` | Required | - |
| `id` | `int` | Required | - |
| `days_of_week` | `str` | Optional | - |
| `precondition_time` | `int` | Optional | - |
| `one_time` | `bool` | Optional | - |
| `enabled` | `bool` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "lat": 87.82,
  "lon": 176.92,
  "id": 62,
  "days_of_week": "days_of_week8",
  "precondition_time": 70,
  "one_time": false,
  "enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

