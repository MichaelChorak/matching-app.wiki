_Wouter will be working on topic 15:_
# Implementing user authentication with passport.js
Passport is authentication middleware for Node. It offers more detailed support for authentication using a username and password but also external login methods like Facebook, Twitter.
It allows us to authenticate against the single sign-on using OAuth providers for Facebook, Twitter, and other social media. But for us the most interesting option for now is to authenticate against a local database at first, and a remote database later.
## Features of Password.js:
* A lot of possible authentication strategies 
* Single sign-on options with OpenID and OAuth 
* Easily handling success and failure 
* Supports persistent sessions 
* Dynamic scope and permissions 
* Possible to implement custom strategies 
* Does not mount routes in application 
* Lightweight code base
# Implementation 
Most tutorials and guides that are totally or partially about passport.js use Mongoose, which is why I consider it a vital package to the workings of password.js.
## Installation 
A simple ``npm install passport`` will do.
## Usage
Logging in works by getting the username and passport from the EJS form, and checking the username against the usernames in the database. Once found it will hash the password and check it against the hashed password in the database.

Checks will catch if any of the data filled in is incorrect in this way, and a success will be returned if both find matches.

Signing up checks really quick if the user already exists, if not? It will create a user model, shove the filled in information in there and save it on the database.
### Hashing
To create a hash I will be using bCrypt, because it's based on JS, and it's an adaptive function: the iteration count can be increased so it remains resistant to brute-force attacks. These two combined make it seem to have a good balance between accessibility when considering my coding skills and reliability as a hashing mechanism. 

To create a hash I only need to call a function, give it the password and have bCrypt return a hashSynch with the hashed password based on a synchronously generated salt and the amount of rounds to pass it through. 

### Basic authentication
Authenticating with passport is done by calling ``passport.authenticate()`` and telling it what 'strategy' to use. It's [Connect](https://github.com/senchalabs/connect#readme) middleware. A fail will respond a ``401`` status. A success with call the next handler and the ``req.user`` property will be set to the now authenticated user, and you can redirect to the rest of the website.
## Warning flashing 
I made sure that if the user has filled in the wrong username or password, or tries using a username that's already taken, that it gets explained to the user why they are not redirected to the main page. 

I did this by sending a message to renders of login or register. These messages are normally empty, but are filled upon being brought there with a ``` return done (null, false, req.flash('message', 'message itself!')```
## Serializing
Passport also needs to serialize and deserialize user instances from a session store in order to support login sessions. So that every subsequent request will not contain the user credentials. It provides two methods for this purpose; ``serializeUser`` and ``deserializeUser``
## Plan
![inlogmodel](https://user-images.githubusercontent.com/43645871/111486198-93598280-8737-11eb-9cab-f0b543ee6448.jpg)

## Source
* [PassportJS & bcrypt hashing](https://code.tyutsplus.com/tutorials/authenticating-nodejs-applications-with-passport--cms-21619)

