Homes are for storing things like messages in lobbies so you can do things like edit them more easily.
```js
let lobby = new inst.Lobby(ctx);

lobby.home = await ctx.channel.send("this is the home message");

lobby.home.edit("now I edit the message");
```