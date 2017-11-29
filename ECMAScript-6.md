# Notizen zu ECMAScript 6

## Inhalt
* [Union, Intersection, Difference von Arrays/Sets](#union-intersection-difference-von-arrayssets)
  * [Union](#union)
  * [Intersection](#intersection)
  * [Difference ](#difference )

***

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