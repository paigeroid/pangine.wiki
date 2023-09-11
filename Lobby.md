Lobbies are the backbone of Pangine and are where most data and players are stored.

<br>

> ## Lobby
> description: Used to store data like players and signals <br>
> properties:
> ```js
> {
>     parent: Pangine, // pangine instance tied to the lobby
>
>     id: String, // the lobby's id
>     ctx: Interaction, // the lobby's context
>     players: Soup, // where players are stored
>     values: Soup, // where lobby values are stored
>     starterPlayerValues: Soup, // where starter player values are stored
>     home: Any, // value that you can use to store things like other messages
>     locked: Boolean, // if the lobby is locked or not
>     
>     Player: Class, // class for adding players
>     Value: Class, // class for creating lobby values
>     StarterPlayerValue: Class, // class for creating starter player values
>     Signal: Class, // class used for creating signals
>
>     close: Function, // deletes the lobby
>     lock: Function, // locks the lobby making it so new players can't join
>     unlock: Function, // unlocks the lobby making it so new players can join
> }
> ```

<br><br>

> ## new Inst.Lobby()
> description: Creates a new lobby <br>
> parameters:
> - context `Interaction`: message or other interaction that the lobby is created using
> - ?settings `Object`: settings for the lobby
>
> settings:
> - starterPlayerValues `Object`: object of values that are automatically applied to players who join the lobby<br>
> - values `Object`: object of values for the lobby<br>
> - players `Array`: array of users that are put in the lobby on creation<br>
> - idLength `Number`: how long the lobby's id will be (defaults to 4)<br>
> - id `String`: lets you set the lobby's id
> ```js
> let lobby = new game.Lobby(ctx);
>
> let lobby = new game.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     },
>     values: {
>         day: 0
>     },
>     players: [
>         user1,
>         user2
>     ]
> });
> ```

<br><br>

> ## Inst.lobbies
> description: a list of lobbies ([Soup](https://github.com/paigeroid/stews/wiki/Soup))
> ```js
> game.lobbies.has(id);
>
> game.lobbies.get(id);
> ```

<br><br>

## Methods
> ## Lobby.close()
> description: deletes the lobby
> ```js
> lobby.close()
> ```

<br><br>

> ## Lobby.lock()
> description: locks the lobby making it so new players can't join
> ```js
> lobby.lock()
> ```

<br><br>

> ## Lobby.unlock()
> description: unlocks the lobby making it so new players can join
> ```js
> lobby.unlock()
> ```