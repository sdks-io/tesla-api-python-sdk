
# Charging Session

*This model accepts additional fields of type Any.*

## Structure

`ChargingSession`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | - |
| `vin` | `str` | Optional | - |
| `model` | `str` | Optional | - |
| `start_date_time` | `str` | Optional | - |
| `stop_date_time` | `str` | Optional | - |
| `total_energy` | `float` | Optional | - |
| `total_time` | `float` | Optional | - |
| `total_cost` | [`TotalCost`](../../doc/models/total-cost.md) | Optional | - |
| `location` | [`Location`](../../doc/models/location.md) | Optional | - |
| `charging_periods` | [`List[ChargingPeriod]`](../../doc/models/charging-period.md) | Optional | - |
| `tariffs` | [`Tariffs`](../../doc/models/tariffs.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "vin": "vin6",
  "model": "model8",
  "start_date_time": "start_date_time6",
  "stop_date_time": "stop_date_time2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

