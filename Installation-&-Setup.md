# Installation
```console
npm i pangine
```
```console
npm i paigeroid/pangine
```

<br>

If you're using the wc starter kit it should be set up like this:
```json
{
	"token": "put your token here",
	"intents": 33283,
	"prefix": "?",

	"compile": {},

	"build": [],

	"plugins": {
		"pangine": "pangine"
	}
}
```

<br>

# Setup
```js
const { Pangine } = wc.pangine
new Pangine("inst");
```