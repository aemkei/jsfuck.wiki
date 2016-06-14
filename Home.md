# JSFuck - How it works

This wiki should document the different approaches to run any JavaScript with the smallest subset of characters.

Note: Currently W.I.P. for a better explanation, read the [Esolang Wiki](https://esolangs.org/wiki/JSFuck) or watch the [Xchars.js](http://slides.com/sylvainpv/xchars-js/) slides.


## `[`,`]` - Brackets

Two use cases: 

1. array literals
2. property access

### Array literals

```js
[] // an empty array
[[]] // an array with one element (another array) 
```

### Property access

```js
[][[]] // undefined
```

Later we will be able to do this:

```js
"abc"[0] // "a" - get single letter
[]["length"] // 0 - get property
[]["fill"] // [].fill - get methods
```

## `+` - Plus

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

## `+[]` - String Casting

Casts to String:

```js
[]          +[] // "" - empty string
+[]         +[] // "0"
[][[]]      +[] // "undefined"
++[][[]]    +[] // "NaN
++[[]][+[]] +[] // "1"
```

as we now have strings, we can get single letters:

```js
 "undefined"      [  0] // "u"
["undefined"][  0][  0] // "u"
[[][+[]]+[] ][+[]][+[]] // "u"
```

or the second letter

```js
[[][+[]]+[]][+[]][           1 ] // n
[[][+[]]+[]][+[]][ ++[[]][+[]] ] // n
```