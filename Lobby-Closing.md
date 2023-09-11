Closing deletes the lobby <br>
You can either close lobbies using Inst.close() or using Lobby.close()
```js
var { game } = wc.pangine.Instances;
let lobby = new game.Lobby(ctx);


game.close(lobby.id);

lobby.close();
```

<br><br>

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