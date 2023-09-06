Closing deletes the lobby <br>
You can either close lobbies using Inst.close() or using Lobby.close()
```js
var { inst } = wc.pangine.Instances;
let lobby = new inst.Lobby(ctx);


inst.close(lobby.id);

lobby.close();
```

<br><br>

> ## Lobby.close()
> description: deletes the lobby <br>
> parameters: None
> ```js
> lobby.close();
> ```

<br><br>

> ## Inst.close()
> description: deletes a lobby <br>
> parameters:
> - ID `String`: ID of the lobby to close
> ```js
> inst.close(id);
> ```