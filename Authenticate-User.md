### Request

POST  /auth

```json
header:
{
  "facebookid": "STRING"
}
```

***

### Response

HTTP 201 Created
```json
{
  "token": "STRING"
}