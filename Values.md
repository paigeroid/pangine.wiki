Values are used for storing info. There are a few different types of values for different classes.

<br>

## Lobby Values
Values for lobbies that are created when the lobby is created or by using new lobby.Value()
```js
let lobby = new inst.Lobby(ctx, {
    values: {
        score: 0
    }
});

console.log(lobby.score); // 0
```

<br>

> ## new Lobby.Value()
> description: creates a new lobby value <br>
> parameters:
> - name `String`: name of the value
> - content `Any`: content of the value
> ```js
> let lobby = new inst.Lobby(ctx);
>
> new lobby.Value("score", 0);
>
> console.log(lobby.score); // 0
> ```

<br><br>

## Player Values
Values for individual players that are created using new player.Value()

<br>

> ## new Player.Value()
> description: creates a new single player value <br>
> parameters:
> - name `String`: name of the value
> - content `Any`: content of the value
> ```js
> let player = lobby.host;
>
> new player.Value("score", 0);
>
> console.log(player.score); // 0
> ```

<br><br>

## Starter Lobby Values
Values for lobbies that are created when the instance is created or by using new inst.StarterLobbyValue()<br>
Starter lobby values are automatically applied onto every newly created lobby
```js
let inst = new Pangine("inst", {
     starterLobbyValues: {
          score: 0
     }
});

let lobby = new inst.Lobby(ctx);

console.log(lobby.score); // 0
```

<br>

> ## new Inst.StarterLobbyValue()
> description: creates a new starter lobby value <br>
> parameters:
> - name `String`: name of the value
> - content `Any`: content of the value
> ```js
> let inst = new Pangine("inst");
>
> new inst.StarterLobbyValue("score", 0);
>
> let lobby = new inst.Lobby(ctx);
>
> console.log(lobby.score); // 0
> ```

<br><br>

## Starter Player Values
Values for players that are created when the lobby is created or by using new lobby.StarterPlayerValue()<br> 
Starter player values are automatically applied onto every player when they join the lobby
```js
let lobby = new inst.Lobby(ctx, {
    starterPlayerValues: {
        score: 0
    }
});

let player = lobby.host;

console.log(player.score); // 0
```

<br>

> ## new Lobby.StarterPlayerValue()
> description: creates a new starter player value <br>
> parameters:
> - name `String`: name of the value
> - content `Any`: content of the value
> ```js
> let lobby = new inst.Lobby(ctx);
>
> new lobby.StarterPlayerValue("score", 0);
>
> let player = lobby.host;
>
> console.log(player.score); // 0
> ```