Welcome to the Capstone_Yum wiki!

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

## User Stories
* As an unregistered User, I want to be able to signup and make a new account by filling out form.
* * While on /signup page:
* * * I will be able to enter my name, email, password into form.
* * * I would like to be logged in upon successful completion of form.
* *  Invalid data on signup form
* * * I would like to be informed of my errors on form and allowed to try again.
