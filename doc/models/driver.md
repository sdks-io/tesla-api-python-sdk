
# Driver

*This model accepts additional fields of type Any.*

## Structure

`Driver`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `my_tesla_unique_id` | `int` | Optional | - |
| `user_id` | `int` | Optional | - |
| `user_id_s` | `str` | Optional | - |
| `vault_uuid` | `str` | Optional | - |
| `driver_first_name` | `str` | Optional | - |
| `driver_last_name` | `str` | Optional | - |
| `granular_access` | `Any` | Optional | - |
| `active_pubkeys` | `List[str]` | Optional | - |
| `public_key` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "my_tesla_unique_id": 40,
  "user_id": 64,
  "user_id_s": "user_id_s4",
  "vault_uuid": "vault_uuid0",
  "driver_first_name": "driver_first_name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

