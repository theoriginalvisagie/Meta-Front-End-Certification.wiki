# Intro To Functional Programming:

## Basic FP Program:
In programing there are two programming paradigms, Functional Programming and Object orientated Programming. Below is an example of Functional Programming for a currency conversion.
```js
var currencyOne = 100;
var currencyTwo = 0;
var exchageRate = 1.2;

function convertCurrency(amount, rate){
  return amount * rate;
}

currencyTwo = convertCurrency(currencyOne, exchageRate);
console.log(currencyTwo);
```

We can use return values from one function inside another function.
```js
function doubleIt(num) {
    return num * 2
}

function objectMaker(val) {
    return {
        prop: val
    }
}

objectMaker(doubleIt(100));
```

## Function Calling and Recursion:

Recursion is simply a function calling itself within it. We do need to provide an exit case for the function otherwise you will end up in an infinite loop.
```js
let counter = 3;

function example(){
  console.log(counter);
  counter--;
  if(counter === 0){
    return;
  }
  
  example();
}
```