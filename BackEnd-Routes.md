# Back-End Routes


## Users
 - POST `/api/users`   ⇒ allows user to create a new account and sign up

## Products Listings
 - GET `/api/products` ⇒ allows user to view all products listed
 - GET `/api/products/:id`  ⇒ allows user to view a specific product

## Reviews
 - GET `/api/products/:id/reviews` ⇒  allows user to view all reviews on a product
 - POST `/api/products/:id/reviews`  ⇒  allows user to create a review won a product
 - PUT `/api/products/:id/reviews/:id`  ⇒ allows the user to update their review
 - DELETE `/api/products/:id/reviews/:id`  ⇒ allows the user to delete their review

## Ratings
 - GET `/api/products/:id/ratings` ⇒  allows user to view average rating on a product
 - POST `/api/products/:id/ratings`  ⇒  allows user to create a rating won a product
 - PUT `/api/products/:id/ratings/:id`  ⇒ allows the user to update their rating 
 - DELETE `/api/products/:id/ratings/:id`  ⇒ allows the user to delete their rating 

## Cart
 - GET `/api/cart/:id` => allows user to view all products in their cart
 - POST `/api/cart/:id` => allows uer to add/create a product into their cart
 - PUT `/api/cart/:id/product/:id` => allows uer to update the quantity of specific product in cart
 - DELETE `/api/cart/:id/product/:id` => allows user to delete specific product from their cart
