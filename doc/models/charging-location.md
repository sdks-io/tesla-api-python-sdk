
# Charging Location

*This model accepts additional fields of type Any.*

## Structure

`ChargingLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | - |
| `mtype` | `str` | Optional | - |
| `distance_miles` | `float` | Optional | - |
| `amenities` | `str` | Optional | - |
| `available_stalls` | `int` | Optional | - |
| `total_stalls` | `int` | Optional | - |
| `site_closed` | `bool` | Optional | - |
| `billing_info` | `str` | Optional | - |
| `location` | [`Location1`](../../doc/models/location-1.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "type": "type0",
  "distance_miles": 123.84,
  "amenities": "amenities0",
  "available_stalls": 60,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

