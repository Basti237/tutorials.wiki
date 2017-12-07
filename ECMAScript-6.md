# Notizen zu ECMAScript 6

## Inhalt
* [Arbeiten mit Strings](#arbeiten-mit-strings)
  * [Template Literals](#template-literals)
  * [Include](#include)
  * [Repeat](#repeat)
* [Arbeiten mit Arrays](#arbeiten-mit-arrays)
  * [Array Deconstruction](#array-deconstruction)
  * [Array klonen](#array-klonen)
  * [Element in Array finden](#element-in-array-finden)
  * [Union](#union)
  * [Intersection](#intersection)
  * [Difference ](#difference)
* [Arbeiten mit Objekten](#arbeiten-mit-objekten)
  * [Objekt Deconstruction](#object-deconstruction)
  * [Objekt klonen](#objekt-klonen)
  * [Teilobjekt generieren](#teilobjekt-generieren)


***
## Arbeiten mit Strings
### Template Literals
```javascript
let name = 'Basti';
let greeting = `Hello ${name}!`;
let lineBreak = (`With
two
linebreak`);
```
### Include
```javascript
'Hello World!'.includes('World'); // true
'Hello World!'.includes('abc'); // false
```
### Repeat
```javascript
'abc_'.repeat(3); // abc_abc_abc_
```
## Arbeiten mit Arrays
### Array Deconstruction
```javascript
let arr = [ 3, 4, 5, 6 ];
let [ first, ...tail ] = arr; // first = 3, tail = [ 4, 5, 6 ]
let [ , second ] = arr; // second = 4
```
### Array klonen
```javascript
/* Nutzung des Spread-Operator */
const array = [1, 2, 3, 4];
const copiedArray = [...array];
copiedArray === array; // false

/* Nutzung der slice([begin[, end]])-Methode */
const copiedArray2 = array.slice();
copiedArray2 === array; // false
```
### Element in Array finden
```javascript
const persons = [
    { name: 'Max', age: 23 },
    { name: 'Hans', age: 43 },
    { name: 'Moritz', age: 67 }
];
// Liefert stets den ersten Treffer, welcher die Bedingung erfüllt
let result = persons.find(p => p.name === 'Moritz'); // {name: "Moritz", age: 67}
```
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
## Arbeiten mit Objekten
### Objekt klonen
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
### Teilobjekt generieren
```javascript
let obj = { name: "Hans", age: 23, valid: true };
let { name, age } = obj;
let partitialObj = { name, age }; // { name: "Hans", age: 23 }
// oder über sofort ausgeführte Funktion
let partObj = (({ name, valid }) => ({ name, valid }))(obj) // { name: "Hans", valid: true }
```