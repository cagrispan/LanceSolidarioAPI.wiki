# Welcome to the LanceSolidarioAPI wiki!

Here you can check all the services provided by the API with expected requests and responses.

## Available Routes

### Auth
```js
server.post('/auth') //return token
```

### User
```js
server.get('/users/:id') //return user
server.put('/users/:id') //create or update user
```

### User Address
```js
server.get('/users/:id/addresses') //return address array
server.post('/users/:id/addresses') //create address
server.put('/users/:id/addresses/:id') //update address
server.delete('/users/:id/addresses/:id') //delete address
```

### User Emails
```js
server.get('/users/:id/emails') //return email array
server.post('/users/:id/emails') //create email
server.put('/users/:id/emails/:id') //update email
server.delete('/users/:id/emails/:id') //delete email
```

### User Telephones
```js
server.get('/users/:id/telephones') //return telephone array
server.post('/users/:id/telephones') //create telephone
server.put('/users/:id/telephones/:id') //update telephone
server.delete('/users/:id/telephones/:id') //delete telephone
```

### User Products
```js 
server.get('/users/:id/products') //return products array
server.get('/users/:facebookId/products/:productId') //return a product
server.post('/users/:id/products') //create product
server.put('/users/:id/products/:id') //update product
```

### User Product Auctions
```js
server.get('/users/:facebookId/products/:productId/auctions') //return auction array
```

### User Auctions
```js
server.get('/users/:id/auctions') //return auctions array
server.post('/users/:id/auctions') //create auction
server.put('/users/:id/auctions/:id') //update auction
```

### User Bids
```js
server.get('/users/:id/bids') //return bid array
server.post('/users/:id/bids') //create bid
server.put('/users/:id/bids/:id') //update bid
```

### User Purchases
```js
server.get('/users/:id/purchases') //return purchases array
server.get('/users/:facebookId/purchases/:purchaseId') //return a purchase
server.get('/users/:facebookId/purchases/:purchaseId/donors/:donorsId') //return an user
server.get('/purchases/:reference') //return a purchase
server.post('/users/:id/purchases') //create purchase
server.put('/users/:id/purchases/:id') //update purchase
```

### Auction
```js
server.get('/auctions') //return auctions array
server.get('/auctions/:id') //return auction
server.get('/auctions/:auctionId/purchases') //return purchase array
```

### Auction Bids
```js
server.get('/auctions/:id/bids') //return bids array
```

### Auction Product
```js
server.get('/auctions/:id/products') //return products array
```

### Images
```js
server.post('/users/:id/products/:id/images') //return image id
server.get('/users/:id/products/:id/images') //return images array
server.del('/users/:id/products/:id/images/:id') //return 204
```

### Institutions
```js
server.get('/institutions/') //return institutions array
server.get('/institutions/:institutionId') // return an institution
```
