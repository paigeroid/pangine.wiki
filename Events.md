Events are used to respond to actions like a player joining or a signal being thrown <br><br>

> ## Inst.on()
> description: listens to events<br>
> alternate: Inst.event()<br>
> parameters: 
> - event `String`: name of the event
> - action `Function`: action that is ran when the event is fired
> ```js
> var { wc } = require('path to index.js');
> var { inst } = wc.pangine.Instances;
>
> inst.on("playerJoin", (player, lobby) => {
>     console.log(`${player.user.username} joined lobby ${lobby.id}`);
> });
> ```

<br> 

## Event List
| Name                        | Action                                                                        | Returns                         |
|-----------------------------|-------------------------------------------------------------------------------|---------------------------------|
| createLobby                 | When a new lobby is created                                                   | Lobby                           |
| updateLobby                 | When a lobby is updated                                                       | Property, Lobby                 |
| closeLobby                  | When a lobby is closed                                                        | Lobby                           |
| lockLobby                   | When a lobby is locked                                                        | Lobby                           |
| unlockLobby                 | When a lobby is unlocked                                                      | Lobby                           |
| playerJoin                  | When a player joins a lobby                                                   | Player, Lobby                   |
| playerLeave                 | When a player leaves a lobby                                                  | Player, Lobby                   |
| updatePlayer                | When a player is updated                                                      | Property, Player, Lobby         |
| createSinglePlayerValue     | When a new value is created using new player.Value                            | Value, Player, Lobby            |
| updateSinglePlayerValue     | When a single player value is updated                                         | Property, Value, Player, Lobby  |
| createMultiPlayerValue      | When a new value is created with a lobby or using new lobby.PlayerValue       | Value, Lobby                    |
| updateMultiPlayerValue      | When a single player value is updated                                         | Property, Value, Lobby          |
| createLobbyValue            | When a new lobby value is created                                             | Value, Lobby                    |
| updateLobbyValue            | When a lobby value is updated                                                 | Property, Value, Lobby          |
| createLobbyValue            | When a new lobby value is created                                             | Value, Lobby                    |
| createSignal                | When a new signal is created                                                  | Signal, Lobby                   |
| throwSignal                 | When a signal is thrown                                                       | Signal, Lobby                   |
| catchSignal                 | When a signal is caught                                                       | Signal, Lobby                   |
| createEvent                 | When a new event is created                                                   | Event                           |

<br>

## Methods
> ## new Inst.Event()
> description: creates a new event <br>
> parameters: 
> - name `String`<br>  
> ```js
> let event = new inst.Event("example");
>
> inst.on("example", () => {
>     // action
> });
> ```

<br>

> ## Event.fire()
> description: fires an event <br>
> parameters: ... <br>
> ```js
> let event = new inst.Event("example");
>
> inst.on("example", (a, b) => {
>     console.log(a, b) // abc 123
> });
>
> event.fire("abc", 123)
> ```

<br>

> ## Event.listen()
> description: listens to an event <br>
> parameters: 
> - action `Function`: action that is ran when the event is fired
> ```js
> let event = new inst.Event("example");
>
> event.listen( (a, b) => {
>     console.log(a, b) // abc 123
> });
>
> event.fire("abc", 123)
> ```