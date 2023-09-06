Pangine uses an instance system where you can make a new instance for different games if you would like to. <br>
Both instances and the main class itself are stored inside of your WillClient instance.

```js
const { Pangine } = wc.pangine;

new Pangine("inst");
```

<br><br>

> ## new Pangine()
> description: creates a new pangine instance
> parameters: 
> - name `String`: name of the instance
> - ?settings `Object`: settings for the instance
>
> settings:
> - starterLobbyValues `Object`: object of values that are automatically applied to new lobbies<br>
> ```js
> new Pangine("snake"); // creates a new instance named snake
>
> new Pangine("frogger"); // creates a new instance named frogger
> ```
> ```js
> new Pangine("inst", {
>     starterLobbyValues: {
>         day: 0
>     }
> });
> ```