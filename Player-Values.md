Players use two kinds of values those being starter player values and player values

<br>


## Starter Player Values
Values for players that are created when the lobby is created or by using new lobby.StarterPlayerValue()<br> 
Starter player values are automatically applied onto every player when they join the lobby
```js
let lobby = new game.Lobby(ctx, {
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
> let lobby = new game.Lobby(ctx);
>
> new lobby.StarterPlayerValue("score", 0);
>
> let player = lobby.host;
>
> console.log(player.score); // 0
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