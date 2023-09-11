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
>     timeout: Timeout, // info for timeouts
>     timeoutTime: Number, // how long the current timeout is
>     timeoutClose: Boolean, // if the lobby should close when it times out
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
> - timeout `Any`: number (seconds) or string (time) that decides how long the timeout lasts
> - timeoutClose `Boolean`: if the lobby should close when it times out (defaults to true)
> - id `String`: lets you set the lobby's id
> ```js
> let lobby = new game.Lobby(ctx);
>
> let lobby = new game.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     },
>
>     values: {
>         day: 0
>     },
>
>     players: [
>         user1,
>         user2
>     ],
>
>     timeout: "3s",
>     timeoutClose: true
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
> description: deletes the lobby <br>
> parameters: 
> - ?reason `String`: reason for the lobby getting closed
> ```js
> lobby.close();
>
> lobby.close("reason");
> ```

<br><br>

> ## Lobby.lock()
> description: locks the lobby making it so new players can't join
> ```js
> lobby.lock();
> ```

<br><br>

> ## Lobby.unlock()
> description: unlocks the lobby making it so new players can join
> ```js
> lobby.unlock();
> ```

<br><br>

> ## Lobby.setTimeout()
> description: unlocks the lobby making it so new players can join<br>
> parameters:
> - ?time `Any`: how long the timeout should be
> ```js
> lobby.setTimeout("5s");
>
> lobby.setTimeout(5);
> ```

<br><br>

> ## Lobby.resetTimeout()
> description: resets the timeout<br>
> parameters:
> - ?time `Any`: how long the timeout should be
> ```js
> lobby.resetTimeout();
>
> lobby.resetTimeout("5s");
>
> lobby.resetTimeout(5);
> ```

<br><br>

> ## Lobby.clearTimeout()
> description: removes the current timeout
> ```js
> lobby.clearTimeout();
> ```