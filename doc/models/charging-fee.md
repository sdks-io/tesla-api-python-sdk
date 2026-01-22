
# Charging Fee

*This model accepts additional fields of type Any.*

## Structure

`ChargingFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `session_fee_id` | `int` | Optional | - |
| `fee_type` | `str` | Optional | - |
| `currency_code` | `str` | Optional | - |
| `pricing_type` | `str` | Optional | - |
| `rate_base` | `float` | Optional | - |
| `rate_tier_1` | `float` | Optional | - |
| `rate_tier_2` | `float` | Optional | - |
| `rate_tier_3` | `float` | Optional | - |
| `rate_tier_4` | `float` | Optional | - |
| `usage_base` | `float` | Optional | - |
| `usage_tier_1` | `float` | Optional | - |
| `usage_tier_2` | `float` | Optional | - |
| `usage_tier_3` | `float` | Optional | - |
| `usage_tier_4` | `float` | Optional | - |
| `total_base` | `float` | Optional | - |
| `total_tier_1` | `float` | Optional | - |
| `total_tier_2` | `float` | Optional | - |
| `total_tier_3` | `float` | Optional | - |
| `total_tier_4` | `float` | Optional | - |
| `total_due` | `float` | Optional | - |
| `net_due` | `float` | Optional | - |
| `uom` | `str` | Optional | - |
| `is_paid` | `bool` | Optional | - |
| `status` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "sessionFeeId": 236,
  "feeType": "feeType4",
  "currencyCode": "currencyCode0",
  "pricingType": "pricingType6",
  "rateBase": 226.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

