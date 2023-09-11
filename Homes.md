Homes are for storing things like messages in lobbies so you can do things like edit them more easily.
```js
let lobby = new game.Lobby(ctx);

lobby.home = await ctx.channel.send("this is the home message");

lobby.home.edit("now I edit the message");
```

<br><br>

## Methods

> ## Inst.homeIds
> description: list of home ids <br>
> ```js
> game.homeIds
> ```

<br><br>

> ## Inst.findHome()
> description: finds the lobby of a home message/message id<br>
> ```js
> let lobby = new game.Lobby(ctx);
>
> let msg = await ctx.channel.send("this is the home message");
>
> lobby.home = msg;
> 
>
> game.findHome(msg); // lobby
> game.findHome(msg.id); // lobby
> ```