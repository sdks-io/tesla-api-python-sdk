
# Charging History Item

*This model accepts additional fields of type Any.*

## Structure

`ChargingHistoryItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `session_id` | `int` | Required | - |
| `vin` | `str` | Required | - |
| `site_location_name` | `str` | Optional | - |
| `charge_start_date_time` | `datetime` | Optional | - |
| `charge_stop_date_time` | `datetime` | Optional | - |
| `unlatch_date_time` | `datetime` | Optional | - |
| `country_code` | `str` | Optional | - |
| `fees` | [`List[ChargingFee]`](../../doc/models/charging-fee.md) | Optional | - |
| `billing_type` | `str` | Optional | - |
| `invoices` | [`List[ChargingInvoice]`](../../doc/models/charging-invoice.md) | Optional | - |
| `vehicle_make_type` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "sessionId": 16,
  "vin": "vin0",
  "siteLocationName": "siteLocationName8",
  "chargeStartDateTime": "2016-03-13T12:52:32.123Z",
  "chargeStopDateTime": "2016-03-13T12:52:32.123Z",
  "unlatchDateTime": "2016-03-13T12:52:32.123Z",
  "countryCode": "countryCode8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

