
# Backup Request

*This model accepts additional fields of type Any.*

## Structure

`BackupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `backup_reserve_percent` | `int` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "backup_reserve_percent": 32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

