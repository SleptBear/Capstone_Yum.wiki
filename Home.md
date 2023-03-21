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
4. Messaging - CRD
  - Users can send messages to other users/owners or restaurant
  - Messages can be viewed on messages page unique to each logged in user
  - Users can delete messages on message page.
5. User Favorites - CRD
  - Page created upon user creation
  - user page can be viewed and navigated to from navbar profile button
  - user can 

6. Bonus Features
  - Profile/User page to display own reviews and ratings
  - Users can leave mark/comment of other users reviews as funny, cool, or useful.
  - View restaurants on Google-Maps API
  - filter businesses by location radius on map
  - User can search for any restaurant by specific filters(name, rating, category, and a price range)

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


## Ratings/Reviews
### Post a Review/Rating
While logged in, User will be able to leave review/rating on restaurant/:id page
- User can enter review and rating along with optional images for location
- User can submit this information and have it displayed in real time.

### Edit a Review and Rating
While logged in, User can change or add to their past reviews/ratings
- While on restaurant/:id page i can edit my review and rating through form page or modal
- Upon successful submission of form everybody will be able to see my changes

### Delete a Review
While logged in, User can remove their past reviews/ratings on any location
- User can perform delete action on /restaurant/:id page or (bonus) user management page
- Review will no longer be displayed to any user and locations rating will reflect change

## Search and Filters
### Search for Restaurants
Any User can use search bar to find locations by name, price range, rating, and category.
- Search bar will be located at center of NavBar
- /search page will display results of search and user is redirected their upon successful search

### Filtered Search
While on /search, User can manually filter search results.
- User can change filters to match name, price range, rating, and category

## Pictures - CRD
While Logged in, User will be able to post pictures to locations or reviews
- User can upload while on /restaurant/:id page
- Upon success, users will see image displayed with relevant reviews and ratings

Any user will be able to view images uploaded by other when viewing /restaurant/:id page
- User will be able to collect better understanding of restaurant

While logged in, User can remove any of their images related to reviews or restaurants.
- Upon successful removal, image will no longer be seen by any user.

# Database Schema
![image](https://user-images.githubusercontent.com/107887726/226687633-ec710575-9aca-4cc8-8a8c-fe11f4ece531.png)

Wireframes
![Landing page yelp](https://user-images.githubusercontent.com/107887726/226486796-c0476fcd-57a9-44d6-a7b7-87f9476ba769.png)
![Yelp bottom of landing page](https://user-images.githubusercontent.com/107887726/226486835-88fb5261-d244-4975-87c3-6898d42ae4ed.png)
![Signup page yelp](https://user-images.githubusercontent.com/107887726/226486847-df5ca493-edde-4c72-bbfb-a93e8ed1a7ab.png)
![Log in Yelp](https://user-images.githubusercontent.com/107887726/226486865-17d16185-19d7-49c6-8770-aaac95e47a7c.png)
![yelp location first half](https://user-images.githubusercontent.com/107887726/226486880-fe69145b-34cb-4ee1-a097-710e500a4382.png)
![Yelp location bottom](https://user-images.githubusercontent.com/107887726/226486890-f5d4f040-7b8d-45da-8c5c-3cc45d73a109.png)
![Yelp profile page (2)](https://user-images.githubusercontent.com/107887726/226689895-5a6f72f2-4b03-4972-860d-6789a295024a.jpg)
![Yelp msg page](https://user-images.githubusercontent.com/107887726/226689195-3291d469-a72b-4b00-9dd9-5fe43c71f660.png)










