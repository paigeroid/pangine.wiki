Players are created from users and they have their own values, methods, and properties that you can use during development.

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