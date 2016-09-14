### Request

GET /users/:id/auctions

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
  "auctions":[
    {
      "id": "INTEGER",
      "product": "INTEGER",
      "donorUser": "INTEGER",
      "buyerUser": "INTEGER",
      "institution": "INTEGER",
      "minimumBid": "DOUBLE",
      "startDate": "DATE",
      "endDate": "DATE"
    }
  ]
}
```