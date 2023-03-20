# Welcome to the Capstone_Yum wiki!

# Yelp Clone
This Yelp clone is a website that allows users to search for restaurants, views pages, leave reviews and ratings.

## MVP List
1. New account creation, login, log out, and guest/demo login
  - Users can sign up, log in, and log out.
  - Users can use a demo log-in to test the site.
  - Users can't use certain features without logging in (example: leaving review or rating).
  - All Users are directed to the search page.
  - Search page will show popular restaurants.
2. Restaurants Page -CRUD
  - Users can view and travel to pages for individual businesses.
  - Users can create a restaurant that they own on site.
  - Business pages include information such as: hours of operation, address, category, rating, number of ratings, phone number, images, and their website link.
  - All Users can view reviews and ratings for individual businesses.
3. Ratings/Reviews - CRUD
  - Logged-in Users can leave ratings and reviews for restaurant they do not own
  - Reviews can be made with or without images
  - All users can views reviews and ratings for each restaurant

4. Search / Filters - CRD
  - User can search for any restaurant by specific filters(name, rating, category, and a price range)
  - Search can also be filtered by categories specified above.

5. Images - CRD
  - Logged-in Users can upload images for specific restaurants
  - Users can view images uploaded  by other users for locations and profiles.
  - Logged-in Users can remove their own images.

6. Bonus Features
  - Profile/User page to display own reviews and ratings
  - Users can leave mark/comment of other users reviews as funny, cool, or useful.
  - View restaurants on Google-Maps API
  - filter businesses by location radius on map

# User Stories

## Users

### Sign Up
- As an unregistered User, I want to be able to signup and make a new account by filling out form.

While on /signup page:
- I will be able to enter my name, email, password into form.
- I would like to be logged in upon successful completion of form.

Invalid data on signup form:
- I would like to be informed of my errors on form and allowed to try again.

### Log In
- As unauthorized User, I want to be able to log into my account via log-in form.

While on /login page:
- Enter email/username and password into form
- Website logs me into account upon successful and correct form completion

When I enter invalid account info to form:
- Website should inform me with "invalid credential, please try again." (vague error message)
- I should be allowed unlimited tries.

### Log Out
While on any page:
- I want to be able to access a user profile button that will possess logout in dropdown.
- I should be redirected to landing page upon successful log out.

## Restaurant Details Page - CRUD
### Create Business
- While logged in, User can create a restaurant on site that they own.

When on the restaurant/new page:
- User can enter all required information for restaurant creation
- User can submit information if inputs pass form validations.

### Read Restaurant Page Details
Any User can navigate to /restaurant/:id:
- User can view basic information about a location along with their reviews
- Logged in User can leave and edit their review/rating

### Update Restaurant Details Page
As logged in owner of location I want to be able to update basic information on /restaurant/:id/edit
- I want to be taken to a form that will allow me to edit previous entries about my location.

### Delete Restaurant
As Owner and logged in User, I want to be able to remove my location from this site
- This can be done from the edit page or user management page (bonus).



