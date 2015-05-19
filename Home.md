Welcome to the AngularMainDessur wiki!

#Initial Setup
1. `npm install`
1. `bower install`
1. `grunt`
1. (if applicable) `leChatServer/grunt`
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
|   +-- test /* Contains all of our tests for our app
```
# Exercice0 
* Show chat messages (`ng-repeat`)
   * Show images (`ng-src` and binding)
   * Show username (binding)
* filter chat message (`ng-filter`)

## Extra
* Show even message as blue and odd message as red (`ng-class`)

# Exercice1

## 1.0 It begins
* Run the server (`cd leChatServer; grunt`)
* Figure out how it is still working (`ng-controller`, controllers/chat.js)
* Run the tests (`grunt karma:unit`)

## 1.1 Lets route stuff
 * Create a default route configuration (`angular.config`, `$routeProvider`)
 * Create a view file for the chat and add a view to our `index.html` (`ng-view`)
 * Create a route and a view for the `user.html` and the `profile.html` page

