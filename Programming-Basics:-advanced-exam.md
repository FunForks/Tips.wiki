# WHAT YOU NEED TO KNOW FOR THE Progamming Basics: advanced EXAM

You should have no difficulty with the Progamming Basics: advanced exam if you are familiar with all the following concepts.


## General concepts
* [Nested arrays](https://www.elated.com/nested-arrays-in-javascript/)
* [Solving a problem](https://www.freecodecamp.org/news/how-to-solve-coding-problems/)

## Objects
* [Creating objects](https://www.freecodecamp.org/news/a-complete-guide-to-creating-objects-in-javascript-b0e2450655e8/)
* [`Object.fromEntries`: create an object from an array of key-value pairs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries) (This is the reverse of the `entries` method below.)
### Creating an array from an object:
  * [`keys`: returns an array of keys](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)
  * [`values`: returns an array of values](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values)
  * [`entries`: returns an array of array of key-value pairs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)(This is the reverse of the `fromEntries` method above.)
### Extending an object
* [`assign`: adds or overwrite existing entries from another object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)

### More details of the Object object
* **[MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**
  

## Array
### Array property
* [`length`: gives the number of items in the array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)

### Array methods
* [`concat`: creates a new array by concatenating other arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
* [`every`: returns `true` all calls return true](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
* [`fill`: replaces all entries with a given value](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
* [`filter`: returns an array of matching elements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
* [`find`: returns the first matching element](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* [`forEach`: calls a function for each element](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* [`includes`: returns true if any element matches](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
* [`indexOf`: returns the index of first matching element](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) (may be 0. No match returns -1)
* [`map`: returns an array of manipulated values](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* [`pop`: removes the last element and returns it](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)
* [`push`: adds an element at the end, returns new length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
* [`reduce`: returns a single value generated from all elements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
* [`reverse`: reverses elements of ***original*** array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)
* [`shift`: removes first element and returns it](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
* [`unshift`: adds and element at the beginning and returns new length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
* [`splice`: adds and/or removes items from array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)

### More details of the Array object
* **[MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**

## Strings
### String methods
#### Working with substrings
* [`includes`: returns `true` if string contains given substring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)
* [`slice`: returns a section of the string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice)
* [`substring`: returns a section of the string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substring)
* [Differences between `slice`, `substring` and `substr`](https://masteringjs.io/tutorials/fundamentals/substring)

#### Other methods
* [`split`: returns an array of characters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) (won't work as expected with multi-byte Unicode characters)
* [`startsWith`: returns `true` if string starts with the given substring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
* [`toLowerCase`: returns string converted to lower case](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase)
* [`toUpperCase`: returns string converted to uppercase](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase)
* [`trim`: returns string minus leading and trailing whitespace](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim)

### String operators
* [`[..."string"]`: similar to "string".split()](https://www.samanthaming.com/tidbits/12-split-string-using-spread/)
* [`+`: concatenates strings (and numbers to strings)](https://masteringjs.io/tutorials/fundamentals/string-concat)
* [`string[index]`: returns character at `index`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#character_access)

### String templates
* [    `use ${variable} in a string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)

### More details of the String object
* **[MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

## Numbers

* [`isNaN()`: returns `true` if the argument cannot be evaluated as a number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN)
* [`parseInt()`: returns an integer if possible, or `NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)

## Boolean logic

* [Equality operators: `==`, `!=`, `===`, `!===`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#equality_operators)
* [Relational operators: `<`, `>` `<=`, `>=`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#relational_operators)
* [Logical operators: `&&`, `||`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#binary_logical_operators)
* [Conditional (ternary) operator: `... ? ... : ...`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
* [`if (...) {...} else if (...) {...} else {...}`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else)

## Loops

* [`for` loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#for_statement)
* [`while` loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#while_statement)
* [`continue` statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#continue_statement)
* [`break` statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#break_statement)


### More details about loops
* **[MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)**


