### Request

GET /users/:id/address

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
  "address":[
    {
      "id": "INTEGER",
      "street": "STRING",
      "number": "INTEGER",
      "complement": "STRING",
      "neighborhood": "STRING",
      "city": "STRING",
      "state": "STRING"
    }
  ]
}
```