# Constructur
A new `lib.ecma.array` instance can be created in three ways

``` matlab
lib.ecma.array(value1, value2, ..., valueN)
lib.ecma.array([value1, value2, ..., valueN])
lib.ecma.array({value1, value2, ..., valueN})
```
The input arguments are optional.

- If no arguments are passed an empty `lib.ecma.array` is returned.
- If only one argument is passed and it is either a cell or an array then that argument is going to be spread. Thus the above three lines are identical.

**return**: `lib.ecma.array`

**NOTE**: Passing a single `char` array, e.g. 'foobar', will be spread. To prevent spreading wrap it in a cell.

``` matlab
lib.ecma.array('foobar') // length -> 6
lib.ecma.array({'foobar'}) // length -> 1
```

# Properties

## data
Contains the array values.

**return**: `cell`

## length
Returns the length of the `lib.ecma.array` instance. Property is dependent and read-only.

**return**: `double`

### example
``` matlab
arr = lib.ecma.array('foo', 'bar', 42);
arr.length // -> 3
```

# Methods

## load(obj, path)
Loads data from a mat-file located at `path`. The mat-file must contain a variable `elm` of type `cell` containing the array values.

**NOTE**: this function alters the object.

## push(*value1, value2, ..., valueN*)
Add the new entry `value` at the end of the array.

- If no argument is passes, then the array is not affected.
- If only one argument is passed and it is either a cell or an array then that argument is going to be spread.

**return**: `lib.ecma.array`

**NOTE**: this function alters the object.

## sort(callback, *dim*)
Sorts the array according to the return value of `callback`, a mapping function `(elm) => {...}`. `dim` is an optional parameter and tells along which dimension the array should be sorted if `lib.ecma.array` is a multi-dimensional array then.

**return**: `lib.ecma.array`

**NOTE**: this function alters the object.

## reverse()
This function reverses simply the order of elements stored in the array.

**return**: `lib.ecma.array`

**NOTE**: this function alters the object.

## indexOf(callback | element)
Returns the id of the first match of `element`. In case of a callback function, i.e. `function_handle`, of the type `(obj) => {...}` which returns a booloan (`true` or `false`) then `indexOf` returns the id of the first match. It is a match when the given callback function returns `true`.

**return**: `double`

Supported are shorthands for `char` arrays and `double`.

``` matlab
arr = lib.ecma.array(42,'foobar')

arr.find(42)
// -> 1

arr.find('foobar')
// -> 2
```

## find(callback)
Returns the first match of `element` for callback function of the type `(obj) => {...}` which returns a booloan (`true` or `false`). It is a match when the given callback function returns `true`.

## min(callback)
Returns the element for which `callback`, a mapping function `(elm) => {...}`, returns the minimal value.

### example
``` matlab
arr = lib.ecma.array('foobar', 'foo', 'a couple of words')

arr.min(@numel) // return element with the least characters.
// -> 'foo'
```