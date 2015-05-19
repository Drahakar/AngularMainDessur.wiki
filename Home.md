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
