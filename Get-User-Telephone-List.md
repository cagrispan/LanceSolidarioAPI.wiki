### Request

GET /users/:id/telephones

```json
header:
{
  "facebookid": "STRING",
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