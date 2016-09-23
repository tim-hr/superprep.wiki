## How do I write clean code?
* It is insufficient for our purposes to rattle out some code that while more or less correct, is unattractive to other programmers.
* This wiki will eventually be updated with a Prep Coding Style Guide for reference. Until that time, please observe the following rather simple example and guidelines.

Clean Code:
```javascript
function isEven(num){
  return num % 2 === 0;
}
```
Not Clean Code:
```javascript
  function isEven(num){
  // num will be a number
console.log(num)
return num % 2 === 0;}
```

## Guidelines for now
* Write DRY ( Don't Repeat Yourself ) Code
* Fix sloppy formatting
* Indent Properly
* Remove stray console.log statements
* Remove old comments ( Your pseudocode )