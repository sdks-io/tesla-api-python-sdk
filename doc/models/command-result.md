
# Command Result

*This model accepts additional fields of type Any.*

## Structure

`CommandResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | `bool` | Required | - |
| `reason` | `str` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "result": false,
  "reason": "reason0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

