Events are used to respond to actions like a player joining or a signal being thrown <br><br>

<br>

> ## Event
> description: events are one way to share data between places and are fired when an action occurs <br>
> properties:
> ```js
> {
>     data: Soup, // data where listeners are stored
>     
>     fire: Function, // fires the event
>     listen: Function // listens to the event
> }
> ```

<br><br>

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
| Name                        | Fired When                                                                        | Returns                         |
|-----------------------------|-----------------------------------------------------------------------------------|---------------------------------|
| createLobby                 | A new lobby is created                                                            | Lobby                           |
| updateLobby                 | A lobby is updated                                                                | Property, Lobby                 |
| closeLobby                  | A lobby is closed                                                                 | Lobby                           |
| lockLobby                   | A lobby is locked                                                                 | Lobby                           |
| unlockLobby                 | A lobby is unlocked                                                               | Lobby                           |
| playerJoin                  | A player joins a lobby                                                            | Player, Lobby                   |
| playerLeave                 | A player leaves a lobby                                                           | Player, Lobby                   |
| updatePlayer                | A player is updated                                                               | Property, Player, Lobby         |
| createPlayerValue           | A new value is created using new player.Value                                     | Value, Player, Lobby            |
| updatePlayerValue           | A player value is updated                                                         | Property, Value, Player, Lobby  |
| createStarterPlayerValue    | A new value is created with a lobby or using new lobby.StarterPlayerValue         | Value, Lobby                    |
| updateStarterPlayerValue    | A starter player value is updated                                                 | Property, Value, Lobby          |
| createLobbyValue            | A new lobby value is created                                                      | Value, Lobby                    |
| updateLobbyValue            | A lobby value is updated                                                          | Property, Value, Lobby          |
| createStarterLobbyValue     | A new value is created with a new instance or using new inst.StarterLobbyValue    | Value                           |
| updateStarterLobbyValue     | A starter lobby value is updated                                                  | Property, Value                 |
| createSignal                | A new signal is created                                                           | Signal, Lobby                   |
| throwSignal                 | A signal is thrown                                                                | Signal, Lobby                   |
| catchSignal                 | A signal is caught                                                                | Signal, Lobby                   |
| createEvent                 | A new event is created                                                            | Event                           |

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