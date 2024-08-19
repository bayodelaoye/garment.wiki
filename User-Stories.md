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

## Portfolio

### View Portfolio

* As a logged in user, I want to be able to view my portfolio.
  * When I'm on the `/portfolio` page:
   * I can see all my assets.
   * I can update my portfolio.
      * So that I can add money.
   * I can delete my portfolio.
      * So that I can sell stocks.

### View Stock Details

* As a logged in _or_ logged out user, I want to be able to view detail of a stock.
  * When I'm on the `/stocks/:stockId` page:
    * I can view the detail of the selected stock.
      * So I can purchase stocks and add them to my portfolio.
      * So I can update the amount of stocks I want to purchase.
      * So I can so I can sell stocks from my portfolio.

### Watchlist

* As a logged in user, I want to be able to view a list of watched stocks.
  * When I'm on the `/stocks/watchlist` page:
    * I can view all of my watched stocks.
      * So I can see the daily price and performance at a glance. 
    * I can add a stock to my watchlist.
    * I can remove a stock from my watchlist. 

### Search

* As a logged in _or_ logged out user, I want to be able to search for a stock. 
  * When I'm on the `/stocks/search`, pages:
    * I can enter the company name or stock symbol. 
      * So that I can view a list of possible matches as the search result. 
    * I can click on a stock.
      * So I can view the details of the stock. 


### Transactions

* As a logged in user, I want to be able to view my transaction history. 
  * When I'm on the `/transactions pages:
    * I can view a list of the 30 most recent transactions. 
    * I can select a time line for transactions. 
    * I can filter the list by transaction type or stock name.
    * I can sort the list by date or amount.  
    * I can click a transaction to see the details.
      * So that I can cancel a pending transaction. 