
## Home Page
### `/`
The home page displays a featured products carousel and a couple of products
* `GET /products`

## Individual Product Page
### `/product/:id`
An individual product's page displays information about the product, including name, image, price, countInStock(true or false), reviews, description
* `GET /restuarants/:id`
* `POST /restaurants/:id/review`
* `POST /restaurants/:id/reservation`

## User Page
### `/user/:id`
A user's page displays a username and email. and allows users the ability to update email and password
* `GET /user/:id`
* `POST /user/:id`

## Cart Page
### `/cart`
A user's cart displays products added to the cart and allows users to checkout, delete products, or update quantity
* `GET /cart/:id`