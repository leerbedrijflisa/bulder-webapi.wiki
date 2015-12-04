# Subscriptions POST

`POST /subscriptions/{channel}`

## Request

Field|Description|???|Allowed values|
|---|---|---|---|
|`administrators`|A comma-separated list of user IDs. Each of these users can edit information about the channel.|Required|Text|
|`authors`|A comma-separated list of user IDs. Each of these users can post messages to the channel.|Required|Text|
|`name`|The name of the channel.|Required|Text|
### Example

```JSON
{
  "administrators": "Joost",
  "authors": "Peter",
  "name":"Lisa"
}
```

## Availability

**Version**

1.0.0-aplha-1 or higher