# User Stories

## Users

### Sign Up '/sign-up'
* As an unregistered and unauthorized user, I can sign up for the website using a sign-up form
    * When on sign up page:
        * I can enter my email, username, password
        * The website logs me in upon sign up completion

    * Upon invalid data
        * The forms shows/explains the validations I failed to pass
        * validations include: username length; password length; email format

### Log in '/log-in'
* As a registered and unauthorized user, I log in using my credentials using a log-in modal form
    * when on '/log-in' modal form, I can enter my email/username and password.
    * upon a successful log in, I am directed to the homepage and have access to all the website's functionality
    * when invalid data is entered, the form indicates validations failed to pass
        * validations include: username length; password length; matching credentials


### Demo User
* A user can access the website Demo on the log in page/modal form
* Most features and functionalities are enabled for the Demo user
* upon sign out, all changes the demo user has made are not saved


## Dashboard Page
### "/" 
(if signed in user)
* Shows  profile picture, username, collection of accounts(s) the user manages, and collection of contact(s) the user has made

(if not signed in user)
* Dashboard empty

## Account Details
### "/accounts/:accountId" 
(if signed in user)
* Shows account info. 
    Includes: Details, Picture Files, Contacts, Orders


## Orders
* User can create orders with truck order details

## Actions
* User can create daily call reports or create events that will notify of future actions that need to take place.


