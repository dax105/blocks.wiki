# Authentication system
OOTS Authentication is quiet simple. It's composed of three basic "elements" - usernames, passwords and tokens. Token is randomly generated string that, together with username, identifies one session. The game is (or will be :-) ) checking it's current token validity before connecting to server. Tokens should have wise timeout, in our implementation, it is valid for 10 minutes.  
The whole system basically needs two web services - we call them **authservice** and **checkservice** in the code. 
## AuthService
Authservice is service that receives _username_ and _password_ and returns valid **_token_** or error code. Username and password are sent from the game/launcher by HTTP POST. If the type of request is not POST, it should return **_ERROR_OTHER_**. If the username/password combination is bad, it should return **_ERROR_BAD_**.
## CheckService
Checkservice receives _username_ and current token. If the token was valid, but it has timeouted, it should return **_ERROR_TIMEOUT_**. If this token never existed, it should return **_ERROR_BAD_**. Otherwise it should return **_FINE_**. It should receive only HTTP POST request and return **_ERROR_OTHER_** if it isn't as well.
## In-game
URLs to these two services are placed in class dax.blocks.auth.AuthManager as final Strings **AUTHSERVICE_URL** and **CHECKSERVICE_URL**. [Launcher](https://github.com/dax105/launcher) needs only AuthService, URL is placed in class com.jboudny.launcher.Authentication.