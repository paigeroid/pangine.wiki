Almost all of the Pangine classes have extra classes alongside them that can add functions and properties to them.
```js
var { inst } = wc.pangine.Instances;


new inst.Lobby.Property("scores", function() {
    return this.players.map( (id, player) => {
        return player.score;
    });
});


new inst.Lobby.Function("leaderboard", function() {
    return this.players.sortBy(this.scores.values, (a, b) => {
        return b - a;
    });
});


let lobby = new inst.Lobby(ctx);


console.log(lobby.scores); // list of all the player's scores
console.log(lobby.leaderboard()); // returns a greatest to least leaderboard of all the players
```

<br><br>

> ## new PangineClass.Function()
> description: creates a new function for a pangine class <br>
> parameters:
> - name `String`: name of the function
> - value `Any`: value of the function (usually a function but if not it'll still work like a function)
> ```js
> var { inst } = wc.pangine.Instances;
>
>
> new inst.Lobby.Function("example", "a");
>
>
> new inst.Lobby.Function("leaderboard", function() {
>     return this.players.sort( (a, b) => {
>         return b.score - a.score;
>     });
> });
>
>
> let lobby = new inst.Lobby(ctx);
>
>
> console.log(lobby.example()); // "a"
> console.log(lobby.leaderboard()); // returns a greatest to least leaderboard of all the players
> ```

<br><br>

> ## new PangineClass.Property()
> description: creates a new property for a pangine class <br>
> parameters:
> - name `String`: name of the property
> - value `Any`: value of the property (usually not a function but a function will work)
> ```js
> var { inst } = wc.pangine.Instances;
>
>
> new inst.Lobby.Property("example", "a");
>
>
> new inst.Lobby.Property("leaderboard", function() {
>     return this.players.sort( (a, b) => {
>         return b.score - a.score;
>     });
> });
>
>
> let lobby = new inst.Lobby(ctx);
>
>
> console.log(lobby.example); // "a"
> console.log(lobby.leaderboard); // returns a greatest to least leaderboard of all the players
> ```