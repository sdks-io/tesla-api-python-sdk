
# Warranty Item

*This model accepts additional fields of type Any.*

## Structure

`WarrantyItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `warranty_type` | `str` | Optional | - |
| `warranty_display_name` | `str` | Optional | - |
| `expiration_date` | `datetime` | Optional | - |
| `expiration_odometer` | `int` | Optional | - |
| `odometer_unit` | `str` | Optional | - |
| `warranty_expired_on` | `str` | Optional | - |
| `coverage_age_in_years` | `int` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "warrantyType": "warrantyType8",
  "warrantyDisplayName": "warrantyDisplayName0",
  "expirationDate": "2016-03-13T12:52:32.123Z",
  "expirationOdometer": 224,
  "odometerUnit": "odometerUnit6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

