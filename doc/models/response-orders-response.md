
# Response Orders Response

*This model accepts additional fields of type Any.*

## Structure

`ResponseOrdersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vehicle_map_id` | `int` | Required | - |
| `reference_number` | `str` | Required | - |
| `vin` | `str` | Required | - |
| `order_status` | `str` | Required | - |
| `order_substatus` | `str` | Required | - |
| `model_code` | `str` | Required | - |
| `country_code` | `str` | Required | - |
| `locale` | `str` | Required | - |
| `mkt_options` | `str` | Required | - |
| `is_b_2_b` | `bool` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "vehicleMapId": 198,
  "referenceNumber": "referenceNumber2",
  "vin": "vin8",
  "orderStatus": "orderStatus6",
  "orderSubstatus": "orderSubstatus2",
  "modelCode": "modelCode6",
  "countryCode": "countryCode6",
  "locale": "locale6",
  "mktOptions": "mktOptions2",
  "isB2b": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

