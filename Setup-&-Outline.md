If you're using the wc starter kit it should be set up like this:
```json
{
	"token": "put your token here",
	"intents": "intents",
	"prefix": "prefix",

	"compile": {},

	"build": [],

	"plugins": {
		"pangine": "pangine"
	}
}
```
Pangine uses an instance system where you can make a new instance for different games if you would like to. <br>
Both instances and the main class itself are stored inside of your WillClient instance.

```js
const { Pangine } = wc.pangine;

new Pangine("game");
```
If you're not using the starter kit then you should export your WC then create your instances
```js
// ...


// adds the plugin and exports stuff
wc.addon("pangine", "pangine");
module.exports = { wc };


// create your instances here after you add the plugin and export the stuff
const { Pangine } = wc.pangine;
new Pangine("game");


// ...
```
If you're using the starter kit you should create your instances before your builders but after the plugins are added
```js
// ...


// exports stuff and adds plugins
module.exports = exp;
if (config.plugins && Soup.from(config.plugins).length > 0) {
	Soup.from(config.plugins).forEach( (call, dir) => {
		wc.addon(call, dir);
	});
}


// create your instances here after plugins are compiled but before builders are ran
const { Pangine } = wc.pangine;
new Pangine("game");


// builders are ran
config.build.forEach( (dir) => {
	wc.build(dir);
});


// ...
```

<br><br>

> ## new Pangine()
> description: creates a new pangine instance
> parameters: 
> - name `String`: name of the instance
> - ?settings `Object`: settings for the instance
>
> settings:
> - starterLobbyValues `Object`: object of values that are automatically applied to new lobbies<br>
> - defaultTimeout `Any`: how long the default timeout should be<br>
> ```js
> new Pangine("snake"); // creates a new instance named snake
>
> new Pangine("frogger"); // creates a new instance named frogger
> ```
> ```js
> new Pangine("game", {
>     starterLobbyValues: {
>         day: 0
>     },
>
>    defaultTimeout: "5s"
> });
> ```

<br><br>

## Using an instance
You can get instances using wc.pangine.Instances
```js
const { game } = wc.pangine.Instances;
```

<br><br>

> ## Pangine Instance
> description: stored in wc.pangine.Instances and contains all info for the specific game. <br>
> properties:
> ```js
> {
>     name: String, // name of the instance
>     parent: WillClient, // tied willclient instance
>
>     StorageID: String, // ID used to store the instance's storage
>     defaultTimeout: Any, // the instance's default timeout
>     storage: Soup, // where things like compiled classes and lobbies are stored
>
>     lobbies: Soup, // where lobbies are stored
>     events: Soup, // where the events are stored
>     signals: Soup, // where the signals are stored
>     homeIds: Soup. // list of home ids from different lobbies
>     
>     Lobby: Class, // class for creating lobbies
>     Event: Class, // class for creating events
>     StarterLobbyValue: Class, // class for creating starter lobby values
>     
>     close: Function, // function to close a lobby
>     lock: Function, // function to lock a lobby
>     unlock: Function, // function to unlock a lobby
>     findHome: Function, // finds the lobby tied to a home message/message id
>     setDefaultTimeout: Function, // sets the default timeout
>     clearDefaultTimeout: Function // clears the default timeout
> }
> ```

<br><br>

## Methods

> ## Inst.close()
> description: deletes a lobby <br>
> parameters:
> - ID `String`: ID of the lobby to close
> - ?reason `String`: reason for the lobby getting closed
> ```js
> game.close(id);
>
> game.close(id, "reason");
> ```

<br><br>

> ## Inst.lock()
> description: locks a lobby making it so players can't join <br>
> parameters:
> - ID `String`: ID of the lobby to lock
> ```js
> game.lock(id);
> ```

<br><br>

> ## Inst.unlock()
> description: unlocks a lobby making it so players can join again <br>
> parameters:
> - ID `String`: ID of the lobby to unlock
> ```js
> game.unlock(id);
> ```

<br><br>

> ## Inst.findHome()
> description: finds the lobby tied to a home message or message id <br>
> parameters:
> - Message `Any`: ID string or message object to find the home of
> ```js
> game.findHome(ctx);
>
> game.findHome(ctx.id);
> ```

<br><br>

> ## Inst.setDefaultTimeout()
> description: sets the instance's default timeout <br>
> parameters:
> - ?time `Any`: how long the timeout should be
> ```js
> game.setDefaultTimeout("5s");
>
> game.setDefaultTimeout(5);
> ```

<br><br>

> ## Inst.clearDefaultTimeout()
> description: clears the instance's default timeout
> ```js
> game.clearDefaultTimeout();
> ```