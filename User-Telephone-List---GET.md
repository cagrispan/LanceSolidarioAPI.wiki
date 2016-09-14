### Request

GET /users/:id/telephones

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
  "telephones":[
    {
      "id": "INTEGER",
      "telephone": "STRING"
    }
  ]
}
```