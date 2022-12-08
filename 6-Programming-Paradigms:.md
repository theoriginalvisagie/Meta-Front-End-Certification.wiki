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

## Classes:

When we need to build multiple objects, we use classes. Classes are essentially a blue print that you can use to build objects of a certain kind as many times as you like.

Below is an example of a class:
```js
class Car{
  constructor(color, speed){
    this.color = color;
    this.speed = speed;
  }
}
```

After the class is defined we can then add as many methods as we need. **NB** the word "function" is not required:
```js
class Car{
  constructor(color, speed){
    this.color = color;
    this.speed = speed;
  }

  turboOn(){
    console.log("Turbo is on!");
  }
}
```

Once the class definition is ready, we can start building the objects:
```js
const car1 = new Car("red", 120);
```

To access the classes method we do it as follows:
```js
const car1 = new Car("red", 120);

car1.turboOn();
```

## OOP Principles:

The four fundamental OOP principles are 
 - inheritance
 - encapsulation
 - abstraction
 - polymorphism

The thing to remember about Objects is that they exist in a hierarchal structure. Meaning that the original base or super class for everything is the Object class, all objects derive from this class. This allows us to utilize the Object.create() method. to create or instantiate objects of our classes.

```js
class Animal { /* ...class code here... */ }

var myDog = Object.create(Animal)

console.log (Animal)
```

### Inheritance:
Inheritance is one of the foundations of object-oriented programming.

In essence, it's a very simple concept. It works like this: 

1. There is a base class of a "thing".
2. There is one or more sub-classes of "things" that inherit the properties of the base class (sometimes also referred to as the "super-class")
3. There might be some other sub-sub-classes of "things" that inherit from those classes in point 2.

Note that each sub-class inherits from its super-class. In turn, a sub-class might also be a super-class, if there are classes inheriting from that sub-class.

```js
class Animal { /* ...class code here... */ }
class Bird extends Animal { /* ...class code here... */ }
class Eagle extends Bird { /* ...class code here... */ }
```

### Encapsulation:

In the simplest terms, encapsulation has to do with making a code implementation "hidden" from other users, in the sense that they don't have to know how our code works in order to "consume" the code. We don't really need to worry or even waste time thinking about how the toUpperCase() method works. All I want is to use it, since I know it's available to me.

### Abstraction:
Abstraction is all about writing code in a way that will make it more generalized.

The concepts of encapsulation and abstraction are often misunderstood because their differences can feel blurry.

It helps to think of it in the following terms: 

 - An abstraction is about extracting the concept of what you're trying to do, rather than dealing with a specific manifestation of that concept. 
 - Encapsulation is about you not having access to, or not being concerned with, how some implementation works internally.

### Polymorphism:

Polymorphism is a word derived from the Greek language meaning "multiple forms". An alternative translation might be: "something that can take on many shapes".

So, to understand what polymorphism is about, let's consider some real-life objects.

 - A door has a bell. It could be said that the bell is a property of the door object. This bell can be rung. When would someone ring a bell on the door? Obviously, to get someone to show up at the door.
 - Now consider a bell on a bicycle. A bicycle has a bell. It could be said that the bell is a property of the bicycle object. This bell could also be rung. However, the reason, the intention, and the result of somebody ringing the bell on a bicycle is not the same as ringing the bell on a door.

The above concepts can be coded in JavaScript as follows:
```js
const bicycle = {
    bell: function() {
        return "Ring, ring! Watch out, please!"
    }
}
const door = {
    bell: function() {
        return "Ring, ring! Come here, please!"
    }
}
```

At this point, one can conclude that the exact same name of the method can have the exact opposite intent, based on what object it is used for.

Now, to make this code truly polymorphic, I will add another function declaration:
```js
function ringTheBell(thing) {
    console.log(thing.bell())
}

ringTheBell(bicycle);
ringTheBell(door);
```

## Inheritance:

Inheritance is simply code that inherits from other code. This works with the prototype object. If we take a look at the following code.
```js
var bird = {
  hasWings: true,
  canFly: true,
  hasFeathers: true
}

var eagle1 = new bird();

// We have access to all the properties within the bird object:
console.log("eagle1 has wings: ", eagle1.hasWings);
console.log("eagle1 can fly: ", eagle1.canFly);
```

We can build build as many objects we want with the bird prototype.

Consider the following class:
```js
class Train {
    constructor(color, lightsOn) {
        this.color = color;
        this.lightsOn = lightsOn;
    }
    toggleLights() {
        this.lightsOn = !this.lightsOn;
    }
    lightsStatus() {
        console.log('Lights on?', this.lightsOn);
    }
    getSelf() {
        console.log(this);
    }
    getPrototype() {
        var proto = Object.getPrototypeOf(this);
        console.log(proto);
    }
}
```

It is possible to implement polymorphism using classes in JavaScript, by inheriting from the base class and then overriding the inherited behavior. To understand how this works, it is best to use an example.

In the code that follows, you will observe another class being coded, which is named HighSpeedTrain and inherits from the Train class.
```js
class HighSpeedTrain extends Train {
    constructor(passengers, highSpeedOn, color, lightsOn) {
        super(color, lightsOn);
        this.passengers = passengers;
        this.highSpeedOn = highSpeedOn;
    }

    toggleHighSpeed() {
        this.highSpeedOn = !this.highSpeedOn;
        console.log('High speed status:', this.highSpeedOn);
    }
}
```

In JavaScript classes, _super_ is used to specify what property gets inherited from the super-class in the sub-class. Notice that in addition to the inherited properties, you also automatically inherit all the methods that exist on the Train prototype, namely, the toggleLights(), lightsStatus(), getSelf(), and getPrototype() methods.