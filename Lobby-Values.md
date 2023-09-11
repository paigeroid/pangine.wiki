Lobbies have two main value things those being lobby values and starter player values

<br>

## Lobby Values
Values for lobbies that are created when the lobby is created or by using new lobby.Value()
```js
let lobby = new game.Lobby(ctx, {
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
> let lobby = new game.Lobby(ctx);
>
> new lobby.Value("score", 0);
>
> console.log(lobby.score); // 0
> ```

<br><br>

## Starter Lobby Values
Values for lobbies that are created when the instance is created or by using new inst.StarterLobbyValue()<br>
Starter lobby values are automatically applied onto every newly created lobby
```js
let game = new Pangine("game", {
     starterLobbyValues: {
          score: 0
     }
});

let lobby = new game.Lobby(ctx);

console.log(lobby.score); // 0
```

<br>

> ## new Inst.StarterLobbyValue()
> description: creates a new starter lobby value <br>
> parameters:
> - name `String`: name of the value
> - content `Any`: content of the value
> ```js
> let game = new Pangine("game");
>
> new game.StarterLobbyValue("score", 0);
>
> let lobby = new game.Lobby(ctx);
>
> console.log(lobby.score); // 0
> ```