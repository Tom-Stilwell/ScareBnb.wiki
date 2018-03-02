## Frontend Routes

* `/` - home page
* `/homes` - index page for homes, optional `&page2` as click through and/or `&filter=2` for search filters
* `/homes/:id` - home show page
* `/wishlists` - saved lists
* `/wishlists/:id` - wishlist show page
* `/trips` - planned and expired trips for current user
* `/inbox` - messages for current user
* `/dashboard` - dashboard for current user
* `/users/show/:id` - user show page
* `/users/show/:id#reviews` - reviews of shown user
* `/s/:search_query` - main search bar results
* `/host` - host a home page

## API Routes
### Homes
* `GET api/homes`
* `GET api/homes/:id`
* `POST api/homes` - host a home
* `PATCH api/homes/:id` - update your home
* `DELETE api/homes/:id` - delete your home posting

### Reviews
* `GET api/homes/:id/reviews` - get all reviews associated with a particular home
* `POST api/homes/:id/reviews` - make a review
* `DELETE api/reviews/:id` - remove your review

### Users
* `GET api/users/:id` - show a user
* `POST api/users` - make a new user
* `PATCH api/users/:id` - update user profile
* `DELETE api/users/:id` - delete user account
* `GET api/users/:id/reviews` - get all reviews about this user

### Wishlists
* `GET api/users/:id/saved` - gets wishlist for current user
* `GET api/wishlists/:id` - gets curated wishlist

### Reservations
* `GET api/users/:id/reservations` - gets current or expired trips associated with current user
* `GET api/homes/:id/reservations` - gets current reservations associated with home

