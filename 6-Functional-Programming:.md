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

When writing FP code, we keep data and functionality separate and pass data into functions only when we want something computed. In functional programming, functions return new values and then use those values somewhere else in the code.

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

## Scope:

We can think of scope as a two way mirror. Only one side is transparent. The code that exists outside of a function is know as **GLOBAL** Scope and the code within a function is know as **LOCAL** scope. Code that falls within the **LOCAL** Scope can see all the code that falls in the **GLOBAL** scope, but not the other way around.

![scope](https://user-images.githubusercontent.com/67701001/206415933-857137f1-c73c-4fb8-98e1-acc844ced65d.jpg)

ES6 introduced **Block** Scope to JavaScript. **Block** scope states that a variable declare within a block of code the variable is only accessible within that block of code.

Block Scope is built when you declare variables with ```let``` or ```const```. You can declare tow variables with the same name using ```let```, but they will only be accusable within their scope.

```js
let color = "red";

if(color == "red"){
  let color = "blue";
}

console.log(color);// Output of "red".
```

```let``` and ```const``` are more strict than ```var```. You can't use the variable before it is declared, you can't redeclare it, it is scoped to it's block.

# Intro To Object-Orientated Programming:

OOP revolves around the idea of organizing our programs using objects to group our data and functionality. Below is an example of an object that would create to store all the data that is related to such an object.
```js
var purchase1 = {
  shoes: 100,
  stateTax: 1.2,
  totalPrice: function(){
    var calculation = purchase1.shoes * purchase1.stateTax;
    console.log("Total Price: ", calculation);
  }
}

purchase1.totalPrice();
```

To further refine the above code, we replace the _purchase1.shoes_ with _this.shoes_. The _this_ keyword simply means that it must use the current objects property.
```js
var purchase1 = {
  shoes: 100,
  stateTax: 1.2,
  totalPrice: function(){
    var calculation = this.shoes * this.stateTax;
    console.log("Total Price: ", calculation);
  }
}

purchase1.totalPrice();
```

