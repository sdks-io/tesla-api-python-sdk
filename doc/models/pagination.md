
# Pagination

*This model accepts additional fields of type Any.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `previous` | `int` | Optional | - |
| `next` | `int` | Optional | - |
| `current` | `int` | Optional | - |
| `per_page` | `int` | Optional | - |
| `count` | `int` | Optional | - |
| `pages` | `int` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "previous": 176,
  "next": 10,
  "current": 16,
  "per_page": 92,
  "count": 210,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

