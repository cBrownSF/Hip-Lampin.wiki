# HTML
`GET` `/ StaticPagesController#root`

# API Endpoints
###  `users`
* `POST /api/users` - signs up a new user

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `listings`

* `GET /api/listings` - returns all listings
* `GET /api/listings/:id` - returns a specific listing
* `POST /api/listings` - creates a new listing for host
* `PATCH /api/listing/:id `- updates a host’s listing
* `DELETE /api/listings/:id` - removes a host’s listings

### `bookings`

* `GET /api/bookings` - returns the users bookings
* `GET /api/bookings/:id` - returns a user’s booking
* `PATCH /api/bookings/:id` - updates a user’s bookings
* `DELETE /api/bookings/:id`- cancels a user’s booking

### `reviews`

* `GET /api/reviews` - gets all reviews for listings
* `POST /api/reviews`  - creates a new review
* `DELETE /api/review/:id` - removes listings
* `PATCH /api/review/:id` - updates a user’s review