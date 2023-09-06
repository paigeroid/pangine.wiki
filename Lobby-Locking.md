Locking makes it so players cannot join the lobby anymore<br>
You can either lock using Inst.lock() or using Lobby.lock()
```js
var { inst } = wc.pangine.Instances;
let lobby = new inst.Lobby(ctx);


inst.lock(lobby.id);

lobby.lock();
```

<br><br>

> ## Lobby.lock()
> description: locks the lobby making it so players can't join <br>
> parameters: None
> ```js
> lobby.lock();
> ```

<br><br>

> ## Lobby.unlock()
> description: unlocks the lobby making it so players can't join <br>
> parameters: None
> ```js
> lobby.unlock();
> ```

<br><br>

> ## Inst.lock()
> description: locks a lobby making it so players can't join <br>
> parameters:
> - ID `String`: ID of the lobby to lock
> ```js
> inst.lock(id);
> ```

<br><br>

> ## Inst.unlock()
> description: unlocks a lobby making it so players can join again <br>
> parameters:
> - ID `String`: ID of the lobby to unlock
> ```js
> inst.unlock(id);
> ```