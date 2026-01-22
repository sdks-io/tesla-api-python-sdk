
# Response Register Partner Response

*This model accepts additional fields of type Any.*

## Structure

`ResponseRegisterPartnerResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_id` | `str` | Required | - |
| `name` | `str` | Required | - |
| `description` | `str` | Optional | - |
| `domain` | `str` | Required | - |
| `ca` | `str` | Optional | - |
| `created_at` | `datetime` | Required | - |
| `updated_at` | `datetime` | Required | - |
| `enterprise_tier` | `str` | Required | - |
| `account_id` | `str` | Required | - |
| `issuer` | `str` | Optional | - |
| `csr` | `str` | Optional | - |
| `csr_updated_at` | `datetime` | Optional | - |
| `public_key` | `str` | Required | - |
| `public_key_hash` | `str` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "client_id": "client_id6",
  "name": "name4",
  "description": "description4",
  "domain": "domain0",
  "ca": "ca8",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z",
  "enterprise_tier": "enterprise_tier8",
  "account_id": "account_id6",
  "issuer": "issuer4",
  "csr": "csr6",
  "csr_updated_at": "2016-03-13T12:52:32.123Z",
  "public_key": "public_key2",
  "public_key_hash": "public_key_hash2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

