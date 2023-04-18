## Users

## **Sign up**

As a new user, I should be able to clearly see a “Sign Up” button which leads to either a separate sign up page or modal.

On the sign up page:
* Should contain styled fields for preferred username, email, and password.
* Successful signup should automatically log a user in and redirect to the homepage, where the user will see the landing page games panel.
* Unsuccessful signup should render descriptive error messages on the form that inform the user how to fix the errors.
* Upon successful sign up and subsequent login, the user should no longer see the “Sign Up” button.
* There should be an option on the form to continue as a Demo User.
***

## **Login**

As an existing user that is currently signed out, I should be able to clearly see a “Login” button which leads to either a separate login page or modal.
On the login page:
* Should contain styled fields for login email/username and password.
* Successful login should redirect to the home page, where the user should see the store games panel.
* Unsuccessful login should render descriptive errors on the form that clearly informs the user how to fix their errors.
* Upon successful login, the user should no longer see the “Login” button.
* There should be an option on the form to continue as a Demo User.
***

## **Demo User**
* As an unregistered user, I should see a Demo User button on both the `/signup` and `/login` pages.
* When I visit either the `/signup` or `/login` pages:
    * I want to be able to click on the Demo User button to log in automatically as a guest.
    * So that I can test the site's features without having to sign up or log in.

## **Logout**

A signed in user should clearly see a Logout button which prompts a warning if the user really wants to logout.
* The button should not be visible to non-logged-in users.
***


## FEATURE: Games 🎮

### Read all games
* As a logged in/ logged out user I should be able to see a list of all games that I can purchase on Summit.

### Read specific game
* As a logged in/ logged out user I should be able to click on a game and be able to see the specific details of that game as well as the reviews listed.

## FEATURE: Reviews 📝

### Read all reviews
* As a logged in/ logged out user I should be able to see a list of all the reviews that have been written on a game.

### Create a new review
* As a logged in user I should be able to create a new review on a game.

### Edit my review
* As a logged in user I should be able to edit my own review that I have made

### Delete my review
* As a logged in user I should be able to delete my own review

## FEATURE: Library 📚

### Read all owned games
* As a logged in User I should be able to see a list of all the games that I own
> - I should be able to click on a specific game to see its details

### Create a new list of games by purchasing
* As a logged in user I should be able to create new entries of games into my list by purchasing from the store page

### Edit the details of my owned games
* As a logged in user I should be able to edit the base info of my game to my liking

### Delete/Uninstall owned games
* As a logged in user I should be able to uninstall games that I no longer want

## FEATURE: Shopping Cart 🛒

### Read a list of all games in my cart
* As a logged in user I should be able to see a list of all the games that I am attempting to purchase in my cart

### Create a new entry in my shopping cart
* As a logged in user I should be able to add entries into my shopping cart of games that I would like to purchase

### Delete/Remove games from my cart
* As a logged in user I should be able to remove entires from my shopping cart that I no longer would like to purchase


