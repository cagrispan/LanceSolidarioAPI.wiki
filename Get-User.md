### Request

GET /users/:id

```json
header:
{
  "token": "STRING"
}

```

***

### Response

HTTP 200 Ok
```json
body: 
{
    "facebookId": "STRING",
    "facebookToken": "STRING",
    "name": "STRING",
    "birthday": "DATE"
}
```