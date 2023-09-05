Lobbies are 

<br>

> ## new Inst.Lobby()
> description: Creates a new lobby <br>
> parameters:
> - context `Interaction`: message or other interaction that the lobby is created using
> - ?settings `Object`: settings for the lobby
>
> settings:
> - starterPlayerValues `Object`: object of values that are automatically applied to players who join the lobby<br>
> - values `Object`: object of values for the lobby
> ```js
> let lobby = new inst.Lobby(ctx);
>
> let lobby = new inst.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     },
>     values: {
>         day: 0
>     }
> });
> ```