Almost all of the Pangine classes have extra classes alongside them that can add functions, properties, and new classes to them.
```js
var { game } = wc.pangine.Instances;


new game.Lobby.Property("scores", function() {
    return this.players.map( (id, player) => {
        return player.score;
    });
});


new game.Lobby.Function("leaderboard", function() {
    return this.players.sortBy(this.scores.values, (a, b) => {
        return b - a;
    });
});


let lobby = new game.Lobby(ctx, {
    starterPlayerValues: {
        score: 0
    }
});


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
> var { game } = wc.pangine.Instances;
>
>
> new game.Lobby.Function("example", "a");
>
>
> new game.Lobby.Function("leaderboard", function() {
>     return this.players.sort( (a, b) => {
>         return b.score - a.score;
>     });
> });
>
>
> let lobby = new game.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     }
> });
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
> var { game } = wc.pangine.Instances;
>
>
> new game.Lobby.Property("example", "a");
>
>
> new game.Lobby.Property("leaderboard", function() {
>     return this.players.sort( (a, b) => {
>         return b.score - a.score;
>     });
> });
>
>
> let lobby = new game.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     }
> });
>
>
> console.log(lobby.example); // "a"
> console.log(lobby.leaderboard); // returns a greatest to least leaderboard of all the players
> ```

<br><br>

> ## new PangineClass.Class()
> description: creates a new already set up pangine class <br>
> parameters:
> - name `String`: name of the function
> - value `Any`: value of the class (usually a class but if not it'll still work like a class)
> ```js
> var { game } = wc.pangine.Instances;
>
>
> new game.Lobby.Class("Leaderboard", class {
>     constructor(func) {
>         let lobby = this.parent;
>
>         if (!func) func = function(a, b) {
>             return b.score - a.score;
>         }
>
>         return lobby.players.sort(func);
>     }
> });
>
>
> let lobby = new game.Lobby(ctx, {
>     starterPlayerValues: {
>         score: 0
>     }
> });
>
>
> console.log(new lobby.Leaderboard()); // returns a greatest to least leaderboard of all the players
> ```