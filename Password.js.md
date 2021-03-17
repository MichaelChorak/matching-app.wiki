_Wouter will be working on topic 15:_
# Implementing user authentication with passport.js
Passport is authentication middleware for Node. It offers more detailed support for authentication using a username and password but also external login methods like Facebook, Twitter.
It allows us to authenticate against the single sign-on using OAuth providers for Facebook, Twitter, and other social media. But for us the most interesting option for now is to authenticate against a local database at first, and a remote database later.
## Features of Password.js:
* A lot of possible authentication strategies 
* Single sign-on with OpenID and OAuth 
* Easily handling success and failure 
* Supports persistent sessions 
* Dynamic scope and permissions 
* Possible to implement custom strategies 
* Does not mount routes in application 
* Lightweight code base
# Implementation 
Most tutorials and guides that are totally or partially about passport.js use mongoose, which is why I consider it a vital package to the workings of password.js.
## Installation 
A simple ``npm install passport`` will do.
## Basic authentication
Authenticating with passport is done by calling ``passport.authenticate()`` and telling it what 'strategy' to use. It's [Connect](https://github.com/senchalabs/connect#readme) middleware. A fail will respond a ``401`` status. A success with call the next handler and the ``req.user`` property will be set to the now authenticated user, and you can redirect to the rest of the website.
## Serializing
Passport also needs to serialize and deserialize user instances from a session store in order to support login sessions. So htat every subsequent rquest will not contain the user credentials. It provides two methods for this purpose; ``serializeUser`` and ``deserializeUser``
## Plan
![inlogmodel](https://user-images.githubusercontent.com/43645871/111486198-93598280-8737-11eb-9cab-f0b543ee6448.jpg)

