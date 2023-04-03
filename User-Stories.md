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

## Bookmarks 
### While logged in, User can bookmark their favorite restaurants on the store page
- User can view their bookmarks on profile page
- User can delete their bookmark from both store page or profile page
## Messaging 
### While logged in, User can send direct messages to store owners
- message can be created from storage page send message prompt
- messages can be viewed/deleted from messages page unique to user