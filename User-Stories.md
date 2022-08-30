# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Restaurants

### Create Restaurants

* As a logged in user, I want to be able to post new restaurants.
  * When I'm on the `/restaurants ` page:
    * I can submit and list a new restaurant.
      * So that I can introduce my business to the public and take reservations.

### Viewing Restaurants

* As a logged in _or_ logged out user, I want to be able to view all restaurants.
  * When I'm on the `/` page:
    * I can view all restaurants.
      * So that I can browse and see what restaurants are available to reserve.

* As a logged in _or_ logged out user, I want to be able to view a specific restaurant and its associated reviews and reservation details.
  * When I'm on the `/restaurants/:id` page:
    * I can view the content of the restaurant details, as well as the associated reviews and ratings.
      * As a restaurant owner, I can check the presentation of my business and make sure all necessary info are listed. 
        * As a customer, I can browse restaurant details, check the availability of a given time and party size.

### Updating Restaurants

* As a logged in user, I want to be able to edit my restaurants by clicking an Edit button associated with the restaurant that I listed.
  * When I'm on the `/myrestaurants`, `/restaurants/:id` pages:
    * I can click "Edit" to make permanent changes to restaurants I have posted.
      * So that I can update/fix any errors I make in my restaurant.

### Deleting Restaurants

* As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/myrestaurants`, `/restaurants/:id` pages:
    * I can click "Delete" to permanently delete a restaurant I have posted.
      * So that when I realize no longer wish to list a restaurant, I can easily take it off.

## Reservations
### Create Reservations

* As a logged in user, I want to be able to make reservations.
  * When I'm on the `/restaurants` or `/restaurant/:id` page:
    * I can make a new reservation.
       * And I can browse, check the availability of a given time and party size, and add special requests before booking.

### Viewing Reservations
* As a logged in _or_ logged out user, I want to be able to view all restaurants.
  * When I'm on the `/myreservations` page:
    * I can view all my reservations.
      * So that I can know what reservations I have made and make changes.

### Updating Reservations

* As a logged in user, I want to be able to edit my reservations by clicking an Edit button associated with the reservation that I made.
  * When I'm on the `/myreservations` pages:
    * I can click "Edit" to make permanent changes to reservations I have posted.
      * So that I can update/fix any errors I make in my reservations.

### Deleting Reservations

* As a logged in user, I want to be able to delete my reservations by clicking a Delete button associated with the reservations.
  * When I'm on the `/myreservations` pages:
    * I can click "Delete" to permanently delete a reservation I have posted.
      * So that when I realize no longer wish to have a reservation, I can easily cancel it.

## Reviews
### Create Reviews

* As a logged in user, I want to be able to make reservations.
  * When I'm on the `/myreviews` or `/restaurant/:id` page:
    * I can make a new review and share my experience with the OpenTaste community.

### Viewing Reviews
* As a logged in _or_ logged out user, I want to be able to view all restaurants.
  * When I'm on the `/myreviews` page:
    * I can view all my reviews.
      * So that I can know what reviews I have made and make changes.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the reviews that I made.
  * When I'm on the `/myreviews` pages:
    * I can click "Edit" to make permanent changes to reviews I have posted.
      * So that I can update/fix any errors I make in my reviews.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the reviews.
  * When I'm on the `/myreviews` pages:
    * I can click "Delete" to permanently delete a reviews I have posted.
      * So that when I realize no longer wish to have a reservation, I can easily cancel it.

## Favorites
### Create Favorites

* As a logged in user, I want to be able to collect my favorite restaurants.
  * When I'm on the `/restaurant/:id` page:
    * I can add a restaurant to my favorites collection.

### Viewing Favorites
* As a logged in _or_ logged out user, I want to be able to view all my favorite collection.
  * When I'm on the `/favorites` page:
    * I can view all my collection of favorite restaurants.
      * So that I can know what restaurants that I wish to try next.

### Updating Favorites

* As a logged in user, I want to be able to edit my favorites collections by clicking an Edit button.
  * When I'm on the `/favorites` pages:
    * I can click "Edit" to make permanent changes to favorite restaurants I have added.
      * So that I can update/fix any errors I make in my collection.

### Deleting Favorites

* As a logged in user, I want to be able to delete my favorite restaurants by clicking a Delete button.
  * When I'm on the `/favorites` pages:
    * I can click "Delete" to permanently delete a restaurant/collection I have posted.
      * So that when I realize no longer wish to have a reservation, I can easily cancel it.
