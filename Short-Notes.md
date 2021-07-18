## Installation 

npm install TypeScript

## Compiler comments

### Don’t check this file
// @ts-nocheck

### Check this file (JS)
// @ts-check

### Ignore the next line
// @ts-ignore

### Expect an error on the next line
// @ts-expect-error

## Operators

### &&=

let a;

let b = 1;
 
// assign a value only if current value is truthy
 
a &&= 'default'; // a is still undefined

b &&=  5; // b is now 5

### ||=

let a;

let b = 1;
 
// assign a value only if current value is false
 
a ||= 'default'; // a is 'default' now

b ||=  5; // b is still 1

### ??=

let a;

let b = 0;
 
// assign a value only if current value is null or undefined
 
a ??= 'default'; // a is now 'default'

b ??=  5; // b is still 0
