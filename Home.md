<center>

# FaJa documentation

</center>

# Language syntax

FaJa id fully object oriented and dynamically typed programming language.

### Class & Object

Every class start with keyword **class** and ends with **endClass**. Object is singleton class => there is only one instance. Class or Object can extend another class using **extends** keyword. Class can contains fields and methods. Fields definition starts with **fields** keyword. Fields can be separated by comma or new line. Fields section ends with **endFields** keyword. Methods starts with **methods** and ends with **endMethods** keyword. One line comments starts with **:-)**

### Methods

Each method starts with **def** keyword and ends with **end** keyword. After def follow method name and in branches there are arguments separated by comma. Local variables are defined using keyword **var**. This class fields or methods can be access using keyword **self:**. Method call is performed by comma. You can also assign come method result or literal or another variable to some variable using **<-** operator.

### Closures

Closure body start with **{** and ends with **}**. After start bracket can be comma separated arguments list. Arguments block ends with **|**. Closure body can be same as method body.

### Literals

String literal is everything between **"** and **"**.  
Number literal is only number.  
Null literal is **null**.  
Bool literals are **true** and **false**.  
Array literal is **[]**.

![](https://raw.githubusercontent.com/xjacka/FaJa/master/Documentation/faja.png)

<center>

# Embeded object reference

<table>

<tbody>

<tr>

<th>Method</th>

<th>Return value</th>

<th>Description</th>

</tr>

<tr>

<th colspan="3">

## Object

</th>

</tr>

<tr>

<td>==(Object a)</td>

<td>Bool</td>

<td>Return true if this reference is equal to _a_ reference.</td>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return String representation of object.</td>

</tr>

<tr>

<td>isNull()</td>

<td>Bool</td>

<td>Return true.</td>

</tr>

<tr>

<th colspan="3">

## String

_extends_ Object</th>

</tr>

<tr>

<td>==(Object a)</td>

<td>Bool</td>

<td>Return true if all characters of _this_ and _a_ are equal.</td>

</tr>

<tr>

<td>length()</td>

<td>Number</td>

<td>Length of String.</td>

</tr>

<tr>

<td>+(Object a)</td>

<td>String</td>

<td>Concatenate String with String representation of object _a_.</td>

</tr>

<tr>

<td>ifTrue(Closure a)</td>

<td>String</td>

<td>Call closure _a_ if string is not empty. Return String.</td>

</tr>

<tr>

<td>ifFalse(Closure a)</td>

<td>String</td>

<td>Call closure _a_ if string is empty. Return String.</td>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return self.</td>

</tr>

<tr>

<td>toNumber()</td>

<td>Number</td>

<td>Try parse String to Number. If string is not number, throw exception.</td>

</tr>

<tr>

<td>split(String a)</td>

<td>Array<String></td>

<td>Split String into Array of Strings using _a_ as delimiter.</td>

</tr>

<tr>

<th colspan="3">

## SystemIO

_extends_ Object</th>

</tr>

<tr>

<td>writeToFile(String a, Object b)</td>

<td>String</td>

<td>Append string representation of _b_ to file with path _a_</td>

</tr>

<tr>

<td>readFromFile(String a)</td>

<td>Array<String></td>

<td>Return array of Strings. Each String represents line of file with name _a_</td>

</tr>

<tr>

<td>out(Object a)</td>

<td>String</td>

<td>Print String _a_ to stdOut and return them.</td>

</tr>

<tr>

<td>inString()</td>

<td>String</td>

<td>Read String from stdIn and return them.</td>

</tr>

<tr>

<td>inNumber()</td>

<td>Number</td>

<td>Read Number from stdIn and return them.</td>

</tr>

<tr>

<td>inBool()</td>

<td>Bool</td>

<td>Read Bool from stdIn and return them.</td>

</tr>

<tr>

<th colspan="3">

## Number

_extends_ Object</th>

</tr>

<tr>

<td>==(Number a)</td>

<td>Bool</td>

<td>Return true if this is equal to _a_.</td>

</tr>

<tr>

<td>+(Number a)</td>

<td>Number</td>

<td>Return this + _a_.</td>

</tr>

<tr>

<td>-(Number a)</td>

<td>Number</td>

<td>Return this + _a_.</td>

</tr>

<tr>

<td>*(Number a)</td>

<td>Number</td>

<td>Return this * _a_.</td>

</tr>

<tr>

<td>/(Number a)</td>

<td>Number</td>

<td>Return this / _a_.</td>

</tr>

<tr>

<td>%(Number a)</td>

<td>Number</td>

<td>Return this % _a_.</td>

</tr>

<tr>

<td>ifTrue(Closure a)</td>

<td>Number</td>

<td>Call closure _a_ if number is not 0\. Return Number.</td>

</tr>

<tr>

<td>ifFalse(Closure a)</td>

<td>Number</td>

<td>Call closure _a_ if number is 0\. Return Number.</td>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return String representation of Number.</td>

</tr>

<tr>

<td>times(Closure a)</td>

<td>Number</td>

<td>Call closure _a_ number times. Return Number.</td>

</tr>

<tr>

<td><(Number a)</td>

<td>Bool</td>

<td>Return true if this is less then _a_.</td>

</tr>

<tr>

<td>>(Number a)</td>

<td>Bool</td>

<td>Return true if this is greater then _a_.</td>

</tr>

<tr>

<td><=(Number a)</td>

<td>Bool</td>

<td>Return true if this is less or equal then _a_.</td>

</tr>

<tr>

<td>>=(Number a)</td>

<td>Bool</td>

<td>Return true if this is greater or equal then _a_.</td>

</tr>

<tr>

<td>abs()</td>

<td>Number</td>

<td>Return absolute value of number.</td>

</tr>

<tr>

<th colspan="3">

## Null

_extends_ Object</th>

</tr>

<tr>

<td>isNull()</td>

<td>Bool</td>

<td>Return true.</td>

</tr>

<tr>

<td>ifTrue(Closure a)</td>

<td>Null</td>

<td>Never call Closure _a_. Return Null.</td>

</tr>

<tr>

<td>ifFalse(Closure a)</td>

<td>Null</td>

<td>Call Closure _a_. Return Null.</td>

</tr>

<tr>

<td>==(Object a)</td>

<td>Bool</td>

<td>Return true if _a_ is Null.</td>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return string representation of Null.</td>

</tr>

<tr>

<th colspan="3">

## Closure

_extends_ Object</th>

</tr>

<tr>

<td>call()</td>

<td>Closure</td>

<td>Call closure code.</td>

</tr>

<tr>

<th colspan="3">

## Bool

_extends_ Object</th>

</tr>

<tr>

<td>==(Bool a)</td>

<td>Bool</td>

<td>Return true if this object is equal to _a_.</td>

</tr>

<tr>

<td>ifTrue(Closure a)</td>

<td>Bool</td>

<td>Call Closure _a_ if this is true. Return Bool.</td>

</tr>

<tr>

<td>ifFalse(Closure a)</td>

<td>Bool</td>

<td>Call Closure _a_ if this is false. Return Bool.</td>

</tr>

<tr>

<td>and(Bool a)</td>

<td>Bool</td>

<td>Return true if this and _a_ are true.</td>

</tr>

<tr>

<td>or(Bool a)</td>

<td>Bool</td>

<td>Return true if this or _a_ are true.</td>

</tr>

<tr>

<td>not()</td>

<td>Bool</td>

<td>Return negation of Bool.</td>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return string representation of Bool.</td>

</tr>

<tr>

<th colspan="3">

## Array

_extends_ Object</th>

</tr>

<tr>

<td>toS()</td>

<td>String</td>

<td>Return string representation of Array.</td>

</tr>

<tr>

<td>ifTrue(Closure a)</td>

<td>Array</td>

<td>Call Closure _a_ if array is not empty. Return Array.</td>

</tr>

<tr>

<td>ifFalse(Closure a)</td>

<td>Array</td>

<td>Call Closure _a_ if array is empty. Return Array.</td>

</tr>

<tr>

<td>each(Closure a)</td>

<td>Array</td>

<td>Call Closure _a_ for each item in array and return array.</td>

</tr>

<tr>

<td>collect(Closure a)</td>

<td>Array</td>

<td>Call Closure _a_ for each item in array and return new array with item returned from closure _a_</td>

</tr>

<tr>

<td>add(Object a)</td>

<td>Array</td>

<td>Add Object _a_ to next empty position.</td>

</tr>

<tr>

<td>add(Number a, Object b)</td>

<td>Array</td>

<td>Add Object _b_ to position _a_.</td>

</tr>

<tr>

<td>get(Number a)</td>

<td>Object</td>

<td>Get Object from position _a_.</td>

</tr>

<tr>

<td>push(Object a)</td>

<td>Array</td>

<td>Add Object _a_ to next empty position.</td>

</tr>

<tr>

<td>pop()</td>

<td>Object</td>

<td>Return and remove Object from last position.</td>

</tr>

<tr>

<td>top()</td>

<td>Object</td>

<td>Return Object from last position.</td>

</tr>

<tr>

<td>size()</td>

<td>Number</td>

<td>Return size of not null items in array.</td>

</tr>

<tr>

<td>contains(Object a)</td>

<td>Bool</td>

<td>Return true if array contains Object _a_.</td>

</tr>

<tr>

<td>select(Closure a)</td>

<td>Array</td>

<td>Return array with items for which Closure _a_ returns true.</td>

</tr>

<tr>

<th colspan="3">

## Thread

_extends_ Object</th>

</tr>

<tr>

<td>run(Closure a)</td>

<td>Thread</td>

<td>Run closure _a_ in new thread.</td>

</tr>

<tr>

<td>wait()</td>

<td>Thread</td>

<td>Waits for this thread to die.</td>

</tr>

</tbody>

</table>

</center>