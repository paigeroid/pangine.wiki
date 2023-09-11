Timeouts are useful for making sure that lobbies don't take up too much space.<br>
Timeouts delete lobbies after a certain amount of time has passed.

```js
let lobby = new game.Lobby(ctx, {
    timeout: "5s"
});

// or

lobby.setTimeout("5s");
```

<br>

You can respond to it closing using the event lobbyTimeout
```js
game.on("lobbyTimeout", (lobby) => {
    console.log(`Lobby ${lobby.id} timed out`;
});
```

<br>

You can also set if the lobby gets automatically closed when it times out
```js
let lobby = new game.Lobby(ctx, {
    timeout: "5s",
    timeoutClose: false
});
```

<br>

You can also set a default timeout with the instance. Default timeouts are timeouts on every lobby.
```js
let game = new Pangine("game", {
    defaultTimeout: "5s"
});

// or

game.setDefaultTimeout("5s");
```

<br><br>

## Methods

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

<br>

## Events

| Name                        | Fired When                                                                        | Returns                         |
|-----------------------------|-----------------------------------------------------------------------------------|---------------------------------|
| lobbyTimeout                | A lobby is timed out                                                              | Lobby, Timeout                  |
| setTimeout                  | A lobby's timeout is set                                                          | Lobby, Timeout                  |
| resetTimeout                | A lobby's timeout is reset                                                        | Lobby, Timeout                  |
| clearTimeout                | A lobby's timeout is cleared                                                      | Lobby                           |
| setDefaultTimeout           | A default timeout is set                                                          | DefaultTimeout                  |
| clearDefaultTimeout         | A default timeout is cleared                                                      | None                            |
