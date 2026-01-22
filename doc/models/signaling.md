
# Signaling

*This model accepts additional fields of type Any.*

## Structure

`Signaling`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enabled` | `bool` | Required | - |
| `subscribe_connectivity` | `bool` | Required | - |
| `use_auth_token` | `bool` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "enabled": false,
  "subscribe_connectivity": false,
  "use_auth_token": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

