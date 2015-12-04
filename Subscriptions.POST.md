# Subscriptions POST

`POST /subscriptions/{channel}`

## Request

Field|Description|???|Allowed values|
|---|---|---|---|
|`emailAddress`|The email address that will receive the messages.|Required|Text|
### Example

```JSON
{
  "emailAddress": "example@example.com"
}
```

## Availability

**Version**

1.0.0-aplha-1 or higher