## Users
* Get the current user : `GET`  `api/users/profile`
* Sign up a user: `POST` `api/user/signup`
* Login a user: `POST` `api/user/login`
* Log out a user: `DELETE` `api/user/logout`

## Restaurants
* Get all restaurants : `GET` `api/restaurants`
* Get details of a restaurant : `GET` `api/restaurants/:id`
* List a new restaurant : `POST` `api/restaurants`
* Update your restaurant : `PUT` `api/restaurants/:id`
* Delete your restaurant : `DELETE` `api/restaurants/:id`

## Reservations
* Get all reservations : `GET` `api/myreservations`
* Get details of a reservation : `GET` `api/myreservations/:id`
* Post a new reservation : `POST` `api/restaurants/:id`
* Update your reservation : `PUT` `api/myreservations/:id`
* Delete your reservation : `DELETE` `api/myreservations/:id`

## Reviews
* Get all reviews : `GET` `api/users/myreviews`
* Get details of a review : `GET` `api/myreviews/:id`
* Post a new review : `POST` `api/restaurants/:id`
* Update your review : `PUT` `api/myreviews/:id`
* Delete your review : `DELETE` `api/myreviews/:id`

## Favorite
* Get all of the favorite restaurants : `GET` `api/users/favorites`
* Add a new favorite restaurant to the list: `POST` `api/users/restaurants/:id`
* Update the favorite list: `PUT` `api/users/favorites/:id`
* Delete the favorite list : `DELETE` `api/users/favorites/:id`