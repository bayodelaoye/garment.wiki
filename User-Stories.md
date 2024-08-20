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

## Garment

### Create Garment

* As a logged in admin, I want to be able to create a new product.
  * When I'm on the `/garment/new` page:
   * I can access a form to create a new garment.
      * The form contains inputs such as the product name and description.

### View Garment

* As a logged in or logged out user, I want to be able to view all the different garments.
  * When I'm on the `/garments/men` page:
   * I can see all the garments for men.
  * When I'm on the `/garments/:garmentId` page:
   * I can see all the details for that particular garment.

### Edit a product listing

* As a logged in admin, I want to be able to edit a garment.
  * When I'm on the `/garment/:garmentId/edit` page:
   * I can choose from a list of products to edit.
      * After the edit is successful, I will be redirected to that product details page.

### Delete a product

* As a logged in admin, I want to be able to delete a product.
  * When I'm on the `/garment/current` page:
   * I can select any garment to delete.
      * Deleted products should not be visible to anyone.

## Reviews

### Create Review
* As a logged in user, I want to be able to create a review for a product.
  * When I'm on the `/product/:garmentId` page:
    * I can view all the reviews of a garment.

### View Reviews
* As a logged in _or_ logged out user, I want to be able to view the reviews of a garment.
  * When I'm on the `/product/:garmentId` page:
    * I can view all the reviews of a garment.

### Update a Review
* As a logged in user, I want to be able to update a review for a product.
  * When I'm on the `/product/:garmentId` page:
    * I can click a button that opens up a modal to edit my review.

### Delete a Review
* As a logged in user, I want to be able to delete a review for a product.
  * When I click on the delete button, it opens up a modal to delete the review:

## Cart

### Add to cart

* As a logged in user, I want to be able to add items to my cart.
  * When I'm on the `/products/women` page:
    * I can click a button to add items to my cart

### View what is in my cart

* As a logged in user, I want to be able to view what's in my cart.
  * When I'm on the `/cart` page:
    * I can view all the items in my cart.

### Update my cart

* As a logged in user, I want to be able to update my cart.
  * When I'm on the `/cart` page:
    * I can increase the quantity of any item I wish to purchase.

### Delete from cart

* As a logged in user, I want to be able to delete from my cart.
  * When I'm on the `/cart` page:
    * I can remove any item from my cart.

## Favorites

### Create/Select a favorite garment

* As a logged in user, I want to be able to add a garment to my list of favorites.  
  * When I'm on the `/favorites` page:
    * I can see a section that displays all my favorite products. 
    * Each product should be represented with its name and an image.

### View favorites

* As a logged in user, I want to be able to view my list of favorite garments.  
  * When I'm on the `/product/:garmentId` page:
    * I can click on a "Add to Favorites" button to add the garment to my favorites list.

### Delete a garment from favorites list

* As a logged in user, I want to be able to remove a garment from my list of favorites.  
  * When I'm on a garment's detail page at `/product/:garmentId and the garment is already in my favorites
    * I can click on a "Remove from Favorites" button to remove the garment from my favorites list.