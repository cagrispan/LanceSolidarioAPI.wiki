### Request

POST/users/:id/address

```json
header:
{
  "token": "STRING"
}
body:
{
  "street": "STRING",
  "number": "INTEGER",
  "complement": "STRING",
  "neighborhood": "STRING",
  "city": "STRING",
  "state": "STRING"
}

```

***

### Response

HTTP 201 Created
```json
body: 
{
  "addressId": "INTEGER"  
}
```