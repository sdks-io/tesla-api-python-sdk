
# Response Live Status Response

*This model accepts additional fields of type Any.*

## Structure

`ResponseLiveStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `solar_power` | `float` | Required | - |
| `energy_left` | `float` | Required | - |
| `total_pack_energy` | `float` | Required | - |
| `percentage_charged` | `float` | Required | - |
| `backup_capable` | `bool` | Required | - |
| `battery_power` | `float` | Optional | - |
| `load_power` | `float` | Optional | - |
| `grid_status` | `str` | Optional | - |
| `grid_power` | `float` | Optional | - |
| `island_status` | `str` | Optional | - |
| `storm_mode_active` | `bool` | Optional | - |
| `timestamp` | `datetime` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "solar_power": 108.14,
  "energy_left": 185.46,
  "total_pack_energy": 65.2,
  "percentage_charged": 141.22,
  "backup_capable": false,
  "battery_power": 211.48,
  "load_power": 248.74,
  "grid_status": "grid_status2",
  "grid_power": 38.0,
  "island_status": "island_status4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

