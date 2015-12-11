# Game Client
<img align="right" src="https://raw.githubusercontent.com/MagnusMogens/Jolt.NET/master/wiki/images/game_client_cd.png" alt="game client class diagram" />

The game client is used to register a game in the API, authenticate the user and to fetch it's data.

## Examples

**Register game and authenticate user**
```C#
GameClient client = new GameClient("gameId", "gameKey");
client.AuthenticateUser("username", "token");
```
Alternatively you can also register a game like this: `client.RegisterGame("gameId", "gameKey");`.  
If the authentication is completed the `AuthenticationCompleted` event is fired.

**Fetch user data**

<img align="right" src="https://raw.githubusercontent.com/MagnusMogens/Jolt.NET/master/wiki/images/user_cd.png" alt="user class diagram" />
```C#
// You can fetch user data by their id..
IEnumerable<User> users = client.FetchUser(101, 500, 524);
// .. or by the username.
User user = client.FetchUserByName("username");
```
If the user data is fetched the `FetchUserCompleted` event is fired;
