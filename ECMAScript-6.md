# Notizen zu ECMAScript 6

## Inhalt
* [JS-Objekte kopieren](#js-objekte-kopieren)
  * [Arrays](#arrays)
  * [Objekte](#objekte)
* [Union, Intersection, Difference von Arrays/Sets](#union-intersection-difference-von-arrayssets)
  * [Union](#union)
  * [Intersection](#intersection)
  * [Difference ](#difference )

***
## Arbeiten mit String
### Include
```javascript
'Hello World!'.includes('World'); // true
'Hello World!'.includes('abc'); // false
```
### Repeat
```javascript
'abc_'.repeat(3); // abc_abc_abc_
```
### Template Literals
```javascript
let name = 'Basti';
let greeting = `Hello ${name}!`;
let lineBreak = (`With
two
linebreak`);
```
## JS-Objekte kopieren
### Arrays
```javascript
/* Nutzung des Spread-Operator */
const array = [1, 2, 3, 4];
const copiedArray = [...array];
copiedArray === array; // false

/* Nutzung der slice([begin[, end]])-Methode */
const copiedArray2 = array.slice();
copiedArray2 === array; // false
```
### Objekte
```javascript
/* Nutzung des Spread-Operator */
let object = { key1: "value", key2: 23 };
let copiedObject = { ...object };
copiedObject === object; // false

/* Nutzung von Object.assign() */
let copiedObject2 = {};
Object.assign(copiedObject2, object);
copiedObject2 === object; // false
```
## Union, Intersection, Difference von Arrays/Sets
### Union
```javascript
let a = new Set([1,2,3]);
let b = new Set([4,3,2]);
let union = new Set([...a, ...b]); // {1,2,3,4}
```
### Intersection
```javascript
let a = new Set([1,2,3]);
let b = new Set([4,3,2]);
let intersection = new Set([...a].filter(x => b.has(x))); // {2,3}
```
### Difference
```javascript
let a = new Set([1,2,3]);
let b = new Set([4,3,2]);
let difference = new Set([...a].filter(x => !b.has(x))); // {1}
```