Welcome to the AngularMainDessur wiki!

#Initial Setup
1. Install nodejs
1. `npm install`
1. `npm install -g bower`
1. `npm install -g grunt-cli`
1. `bower install`
1. `grunt`
1. (if applicable) `cd leChatServer; npm install; grunt`
1. (if applicable) `grunt karma:unit`

# Project Structure
```
.
+-- Exercice0 /* This is where you start your journey */
+-- Exercice1 /* This is where you will do most of your work */
+-- FinalApp /* This is the app all the exercices are based of and where you can look for easy answers */
|   +-- app
|   |   +-- images
|   |   +-- scripts /* Where most of our app will be */
|   |   |   +-- controllers
|   |   |   +-- services
|   |   |   +-- app.js /* Our main app module */
|   |   +-- styles
|   |   |   +-- main.css /* our poorly named css file */
|   |   +-- views /* where our different views live */
|   |   |   +-- main.html /* The main chat page */
|   |   |   +-- profile.html /* Show the current user profile and allows modifications */ 
|   |   |   +-- user.html /* Show information about a users that posted a message */
|   +-- bower_component /* This is where bower puts all our libraries */
|   +-- dist /* This is where the final version of the app will be produced, we won't use it */
|   +-- leChatServer /* This will be our file / REST endpoint server, to be used once you do routing */
|   +-- node_modules
|   +-- test /* Contains all of our tests for our app */
```
# Exercice0 
* Show chat messages (`ng-repeat`)
   * Show images (`ng-src` and binding)
   * Show username (binding)
* filter chat message (`ng-filter`)
* Send text input and a preview (`ng-input`, binding)

## Extra
* Show even message as blue and odd message as red (`ng-class`)

# Exercice1

## 1.0 It begins
* Run the server (`cd leChatServer; grunt`), it can be accessed at `localhost:3000`
* Figure out how it is still working (`ng-controller`, controllers/chat.js)
* Run the tests (`grunt karma:unit`)

## 1.1 Lets route stuff
 * Create a default route configuration (`angular.config`, `$routeProvider`)
 * Create a view file for the chat and add a view to our `index.html` (`ng-view`)
 * Create a route and a view for the `user.html` and the `profile.html` page
 * Make sure that the links at the top of the page now works
 * Add an url on the chat page for each username that, when clicked, send us to the 'user/:username' page

## 1.2 Forms
 * Create a simple form in the profile view that shows
    * The name (as a required field)
    * The Age
    * The Email
    * Help message when the form is invalid (`ng-messages`, `$invalid`, `$error`)
    * The submit button should not send anything if the form is invalid (fake it for now)
    * Write tests that shows that your submit only works if the form is valid

## 1.3 $http
 * Reset your server :) (It will be less confusing this way)
 * Create a chatService that will get and sendthe message from our REST endpoint (`GET/POST /chat`, `$http`).
 * Create a userService that will get the user from our REST endpoint (`GET /users/infoSlow/:userName`)
    * the userService will also be responsible for getting and saving the profile (`GET/POST /users/profile`)
 * The user information service is quite slow, make sure you have a message that shows that we are actually doing something, until the service sends a response.
 * Write some tests that show that your service contacts the right endpoint (`$httpEndpoint`)
 * Make sure you are no longer showing the status once the user service sent a response

## 1.4 Callback hell
 * Lets look at how hellish callback can be :S

## 1.5 Promises
 * Lets not write an epic staircase of doom
 * The current user service is super slow and costs alot, let's try our other service that is super cheap but unfortunately less reliable.
    * Get users information from `GET /users/infoFast/:userName` instead of the slow one
    * The fast one fails alot :(, make sure to use the slowone if the fast one fails.
 * Once you send a chat message, you should automaticaly get new messages (promise chaining)
 * Don't forget to write tests!

## 1.6 Gravy
 * Let go your imagination and improve your chat as you want!


