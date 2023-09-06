Players are created from users and they have their own values, methods, and properties that you can use during development.

<br><br>

> ## Player
> description: Players in the game<br>
> properties:
> ```js
> {
>     parent: Lobby, // lobby the player is in
>
>     user: User, // user of the player
>     values: Soup, // where player values are stored
>     
>     Value: Class, // class for creating lobby values
>
>     leave: Function, // leaves the lobby
> }
> ```

<br><br>

> ## new Lobby.Player()
> description: creates a new player<br>
> parameters:
> - user `User`: user to create the player from
> ```js
> let player = new lobby.Player(user);
> ```

<br><br>

> ## Lobby.players
> description: a list of players in a lobby ([Soup](https://github.com/paigeroid/stews/wiki/Soup))
> ```js
> lobby.players.has(id);
>
> lobby.players.get(id);
> ```

<br><br>

## Methods
> ## Player.leave()
> description: makes the player leave the lobby
> ```js
> player.leave()
> ```