# Messages POST

`POST /messages/{channel}`

## Request

Field     | Description															| ??? 	   | Allowed values
----------|---------------------------------------------------------------------|----------|--------------
`text` | The contents of the message						| Required | text
`author`  | The name of the sender	                                        | Required | text

### Example

```JSON
{
  "text": "Good morning everyone!",
  "author": "Tyrone"
}
```

## Availability

**Version**

1.0.0-aplha-1 or higher