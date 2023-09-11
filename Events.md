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
> var { game } = wc.pangine.Instances;
>
> game.on("playerJoin", (player, lobby) => {
>     console.log(`${player.user.username} joined lobby ${lobby.id}`);
> });
> ```

<br>

## Methods
> ## new Inst.Event()
> description: creates a new event <br>
> parameters: 
> - name `String`<br>  
> ```js
> let event = new game.Event("example");
>
> game.on("example", () => {
>     // action
> });
> ```

<br>

> ## Event.fire()
> description: fires an event <br>
> parameters: ... <br>
> ```js
> let event = new game.Event("example");
>
> game.on("example", (a, b) => {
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
> let event = new game.Event("example");
>
> event.listen( (a, b) => {
>     console.log(a, b) // abc 123
> });
>
> event.fire("abc", 123)
> ```