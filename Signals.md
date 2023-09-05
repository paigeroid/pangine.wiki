Signals are used for sharing info between two places using a throw and catch system

<br>

> ## new Lobby.Signal()
> description: creates a new signal for that lobby<br>
> parameters:
> - name `String`: name of the signal
> ```js
> let lobby = new inst.Lobby(ctx);
>
> let signal = new lobby.Signal("example");
> ```

<br>

> ## Signal.throw()
> description: throws information given<br>
> parameters: Any<br>
> ```js
> let lobby = new inst.Lobby(ctx);
> 
> let signal = new lobby.Signal("example");
>
> signal.throw("abc", 123);
> ```

<br>

> ## Signal.catch()
> description: throws information given<br>
> parameters: Any<br>
> ```js
> let lobby = new inst.Lobby(ctx);
> 
> let signal = new lobby.Signal("example");
>
> inst.on("throwSignal", (signal) => {
>     let [a, b] = signal.catch();
>
>     console.log(a, b); // abc 123
> });
>
> signal.throw("abc", 123);
> ```
