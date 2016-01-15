# Authentication system
OOTS Authentication is quite simple. It's composed of three basic "elements" - usernames, passwords and tokens. Token is a randomly generated string that, together with the username, identifies one session. The game is (or will be :-) ) checking it's current token validity before connecting to a server. Tokens should have wise timeout, in our implementation, they're valid for 10 minutes.  
The whole system needs two web services - we call them **authservice** and **checkservice** in the code. 
## AuthService
Authservice is a service that receives an _username_ and a _password_ and returns a valid **_token_** or an error code. The username and the password are sent from the game/launcher using HTTP POST. If the type of request is not POST, it should return **_ERROR_OTHER_**. If the username/password combination is bad, it should return **_ERROR_BAD_**.
## CheckService
Checkservice receives the _username_ and the current token. If the token was valid, but it has timeouted, it should return **_ERROR_TIMEOUT_**. If this token has never existed, it should return **_ERROR_BAD_**. Otherwise, it should return **_FINE_**. It should only receive HTTP POST request and return **_ERROR_OTHER_** if it isn't as well.
## In-game
URLs to these two services are placed in class dax.blocks.auth.AuthManager as final Strings **AUTHSERVICE_URL** and **CHECKSERVICE_URL**. [Launcher](https://github.com/dax105/launcher) needs only the AuthService, URL is placed in class com.jboudny.launcher.Authentication.