# Welcome to the LanceSolidarioAPI wiki!

Here you can check all the services provided by the API with expected requests and responses.

## Available Routes

### AUTH
```js
server.post('/auth') //return token
```

### USER
server.get('/users/:id') //return user
server.put('/users/:id') //create or update user

### User Address
server.get('/users/:id/address') //return address array
server.post('/users/:id/address') //create address
server.put('/users/:id/address/:id') //update address
server.delete('/users/:id/address/:id') //delete address

### User Emails
server.get('/users/:id/emails') //return email array
server.post('/users/:id/emails') //create email
server.put('/users/:id/emails/:id') //update email
server.delete('/users/:id/emails/:id') //delete email

### User Telephones
server.get('/users/:id/telephones') //return telephone array
server.post('/users/:id/telephones') //create telephone
server.put('/users/:id/telephones/:id') //update telephone
server.delete('/users/:id/telephones/:id') //delete telephone

### User Auctions
server.get('/users/:id/auctions') //return auctions array
server.post('/users/:id/auctions') //create auction
server.put('/users/:id/auctions/:id') //update auction

### User Bid
server.get('/users/:id/bids') //return bid array
server.post('/users/:id/bids') //create bid
server.put('/users/:id/bids/:id') //update bid

### User Products 
server.get('/users/:id/products') //return products array
server.post('/users/:id/products') //create product
server.put('/users/:id/products/:id') //update product

### User Purchases
server.get('/users/:id/purchases') //return purchases array
server.post('/users/:id/purchases') //create purchase
server.put('/users/:id/purchases/:id') //update purchase

### Auction
server.get('/auctions') //return auctions array
server.get('/auctions/:id') //return auction

### Auction Bids
server.get('/auctions/:id/bids') //return bids array