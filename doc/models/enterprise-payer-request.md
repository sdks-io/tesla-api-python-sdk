
# Enterprise Payer Request

*This model accepts additional fields of type Any.*

## Structure

`EnterprisePayerRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `role` | `str` | Required | - |
| `federation_id` | `str` | Optional | - |
| `account_id` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "role": "role0",
  "federation_id": "federation_id0",
  "account_id": "account_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

