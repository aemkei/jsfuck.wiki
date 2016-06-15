# JSFuck - How it Works

This wiki should document the different approaches to run any JavaScript with the smallest subset of characters.

Note: Currently W.I.P. for a better explanation, read the [Esolang Wiki](https://esolangs.org/wiki/JSFuck) or watch the [Xchars.js](http://slides.com/sylvainpv/xchars-js/) slides.


## `[`,`]` – Brackets

Two use cases: 

1. array literals
2. property access

### Array Literals

```js
[] // an empty array
[[]] // an array with one element (another array) 
```

### Array Access

```js
[][[]] // undefined
```


Later we will be able to do this:

```js
"abc"[0] // "a" - get single letter
[]["length"] // 0 - get property
[]["fill"] // [].fill - get methods
```

## `+` – Cast to Number

Three use cases:

1. cast to Number
2. increment numbers
3. add two numbers
4. concat strings

### Cast to Number

```js
+[] // 0 - the number 0
```

increment numbers

```
++[ 0  ][  0  ] // 1
++[ [] ][ +[] ] // 1
```

```
++[][[]] // ++undefined = NaN
```

add two numbers

```js
          1 +           1 // 2
++[[]][+[]] + ++[[]][+[]] // 2
```

Shorter by using ++:

```js
++[          1][  0] // 2
++[++[[]][+[]]][+[]] // 2
```

## `+[]` – Casting to String

Casts to String:

```js
[]          +[] // "" - empty string
+[]         +[] // "0"
[][[]]      +[] // "undefined"
++[][[]]    +[] // "NaN
++[[]][+[]] +[] // "1"
```

## `[i]` – Get Single Characters

As we have strings, we can get single letters:

```js
 "undefined"      [  0] // "u"
["undefined"][  0][  0] // "u"
[[][+[]]+[] ][+[]][+[]] // "u"
```

```js
[[][+[]]+[]][+[]][           1 ] // n
[[][+[]]+[]][+[]][ ++[[]][+[]] ] // n
```

Since we have "NaN" and "undefined", we got the following characters: `N`,`a`,`d`,`e`,`f`,`i`,`n`,`u`.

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

Resulting chars: `I`,`f`,`i`,`n`,`t`,`y`,`+`.


## `[]["method"]` – Access Methods

Newly combinded characters can form method names. These can be accessed:

```js
[]["f"+"i"+"n"+"d"]
[]["find"]
[] .find
```

*Note*: The characters from "undefined", "NaN" and "Infinity" only give us access to this one method `.find`.

## `method+[]` – Method Definitions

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
* ` `, `{`,`}`,(`,`)`,`[`,`]

Resulting methods: 

* `.concat` 
* `.find`.


**Note**: This is the output for Chrome. Firefox will output a sloghtly different string with additional linebreaks using `\n`.