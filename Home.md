# JSFuck - How it Works

This wiki should document the different approaches to run any JavaScript with the smallest subset of characters.

Note: Currently W.I.P. for a better explanation, read the [Esolang Wiki](https://esolangs.org/wiki/JSFuck) or watch the [Xchars.js](http://slides.com/sylvainpv/xchars-js/) slides.

## `[]` – Brackets

Let's start with the opening and closing brackets and see what is possible here. They are super useful for this project and it are considered as a core element because they provide a way to 1. deal with arrays and 2. access properties and methods.


### `[]` – Array Literals

Create new arrays:

```js
[] // an empty array
[[]] // an array with one element (another array) 
```

### `[X][i]` – Array / Object Access

```js
[][[]]   // undefined, same as [][""]
```

Later we will be able to do this:

```js
"abc"[0]     // get single letter
[]["length"] // get property
[]["fill"]   // get methods
```

## `+` – Plus Sign

This symbol is useful two, because it allows us to create number, add two values, cancat strings and (combined with '[]') create strings.

The current version of JSFuck uses it a lot but we not sure, if they are fundamental.

### Cast to Number

```js
+[] // 0 - the number 0
```

### Increment Numbers

```
++[ 0  ][  0  ] // 1
++[ [] ][ +[] ] // 1
```

### Getting `NaN`

Incrementing `undefined` will result in not-a-number:

```
++[][[]]    // ++undefined = NaN
```

### Add Numbers

```js
          1 +           1 // 2
++[[]][+[]] + ++[[]][+[]] // 2
```

A shorter way using ++:

```js
++[          1][  0] // 2
++[++[[]][+[]]][+[]] // 2
```

Using this technique, we are able to access all digits:

`0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`   

### `+[]` – Casting to String

Combining the brackets and the plus sign, allows us to turn other values into strings.

Casts to String:

```js
[]          +[] // "" - empty string
+[]         +[] // "0"
[][[]]      +[] // "undefined"
++[][[]]    +[] // "NaN
++[[]][+[]] +[] // "1"
```

### `"word"[i]` – Get Single Characters

As we have strings, we can get single characters:

```js
 "undefined"      [  0] // "u"
["undefined"][  0][  0] // "u"
[[][+[]]+[] ][+[]][+[]] // "u"
```

```js
[[][+[]]+[]][+[]][           1 ] // n
[[][+[]]+[]][+[]][ ++[[]][+[]] ] // n
```

Since we have "NaN" and "undefined", we got the following characters: 

`N`,`a`,`d`,`e`,`f`,`i`,`n`,`u`.

## `+` – Combine Characters

Now we can concat characters to new weords.

```js
// can be written using []+ only:
"undefined"[4] // "f"
"undefined"[5] // "i"
"undefined"[6] // "n"
"undefined"[8] // "d"

// combine using +
"f"+"i"+"n"+"d" // "find"
```

## `"e"` – Special Numbers

As we have the chacter "e" from "undefined", we can use that to construct special numbers:

```js
+("1e308")     //  1e+308
+("1e308") +[] // "1e+308"
+("1e309")     //  Infinity
+("1e309") +[] // "Infinity"

```

Resulting chars: 

`I`,`f`,`i`,`n`,`t`,`y`,`+`.


## `[]["method"]` – Access Methods

Newly combinded characters can form method names. These can be accessed using the square brackets notation:

```js
[]["f"+"i"+"n"+"d"] // where "f" is the first char of "false" and so on
[]["find"]          // same as the dot syntax:
[] .find
```

*Note*: The characters from "undefined", "NaN" and "Infinity" only give us access to this one method `.find`.

## `method+[]` – Get Method Definitions

We can cast a method to a String and get it's definition:

```js
[]["find"] +[]
```

This will return the following String:

```js
"function find() { [native code] }"
```

Resulting characters: 

* `a`,`c`,`d`,`e`,`f`,`i`,`n`,`o`,`t`,`u`,`v`
* ` `, `{`, `}`, `(`, `)`, `[`,`]`

Resulting methods: 

* `.concat` 
* `.find`.


**Note**: This is the output for Chrome. Firefox will output a sloghtly different string with additional linebreaks using `\n`.