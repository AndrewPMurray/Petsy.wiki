## Users
  ### Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

      - [ ] A link/button appears in the navigation for Sign Up when not already signed in
      - [ ] When clicking the link/button a modal appears with Sign Up form.
      - [ ] After filling out the form and clicking a Submit button an account is created. 
      - [ ] If the form has errors upon submission, the errors are displayed back to the user and the form is re-rendered with fields filled with the user's previous input
      - [ ] The user is redirected to the home page.
      - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in.

 ### Sign In
  * As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

       - [ ] A link/button appears in the navigation for Sign In when not already signed in
       - [ ] When clicking the link/button a modal appears with sign in form requiring email and password.
       - [ ] After filling out the sign-in form with email and password and clicking a sign in button the user is logged in
       - [ ] If the user mistypes their sign in or sign in information doesn't match the database of users, a error message will be rendered and the sign-in form will be re-rendered
       - [ ] The user is redirected to their account's home page
       - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in

 ### Demo User
  * As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up 

       - [ ] A demo user login button is clearly visible sign-in modal.


 ## Product Listings / User Homepage
### View Product Listings
  * As an unauthorized and unlogged in user:
       - [ ] I can view sections of product listings.
       - [ ] I can click on a product listing and be redirected to the product's individual page
       - [ ] Product information will be display on /products/:id page    
  
 ## Product Listing Detail Page
### View Product Listing Details
  * As an unauthorized and unlogged in user:
       - [ ] I can view all individual products and their associated information(reviews, ratings)

  * As a logged in user:
       - [ ] I can view product details and edit my reviews and lists
       - [ ] I can add a product to my cart
       - [ ] I can leave a review on a purchased product

 ## Cart 
    * As a logged in user:
     - [ ] I can view the products I have added.
     - [ ] I can edit the quantity of each product I want to purchase
     - [ ] I can remove a product from my cart.
     - [ ] I can click "Checkout" to purchase my items

 ## Reviews/Ratings
### Create Reviews/Ratings
  * As a registered user, I would like to be able to write a review and give a rating for a purchased product
     - [ ] I can click a star to give it 1 to 5 rating.
     - [ ] I can type out a review in a textbox
     - [ ] I can select an image for my review
  * As a registered user, I would like to be able to see the reviews I have submitted
     - [ ] I can see my review at the top of the reviews on the product's page
     - [ ] I can see my reviews in my Purchases page by each product. 

### Read Reviews/Ratings
  * All users are able to read reviews and ratings for a specific product
  * As a registered user, I would like to be able to see the reviews I have submitted
     - [ ] I can see my review at the top of the reviews on the product's page
     - [ ] I can see my reviews in my Purchases page by each product. 

### Update Reviews/Ratings
 * As a registered user, I would like to be able to edit the reviews I have made
     - [ ] I can click edit in my Purchases page under each review

### Delete Reviews
  * As a logged in and authorized user, I would like to be able to delete my reviews
      - [ ] I can click delete in my Purchases page under each review
