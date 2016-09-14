### Request

GET /users/:id/emails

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
  "emails":[
    {
      "id": "INTEGER",
      "email": "STRING"
    }
  ]
}
```