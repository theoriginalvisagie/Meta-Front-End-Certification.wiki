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

## Default Parameters:
A useful a ES6 feature allows me to set a default parameter inside a function definition  First, .

What that means is, I'll use an ES6 feature which allows me to set a default parameter inside a function definition, which goes hand in hand with the defensive coding approach, while requiring almost no effort to implement.

```js
function withDefaultParams(number = 10) {
    console.log('Result:', number * number)
}
```

## Designing an OO Program:

There are two keywords that are essential for OOP with classes in JavaScript. These keywords are ```extends``` and ```super```.
 - extends: Allows us to inherit from an existing class.
 - super:  Allows us to "borrow" functionality from a super-class, in a sub-class.

1. The Animal class' constructor will have two properties: color and energy 
2. The Animal class' prototype will have three methods: isActive(), sleep(), and getColor(). 
3. The isActive() method, whenever ran, will lower the value of energy until it hits 0. The isActive() method will also report the updated value of energy. If energy is at zero, the animal object will immediately go to sleep, by invoking the sleep() method based on the said condition. 
4. The getColor() method will just console log the value in the color property. 
5. The Cat class will inherit from Animal, with the additional sound, canJumpHigh, and canClimbTrees properties specific to the Cat class. It will also have its own makeSound() method. 
6. The Bird class will also inherit from Animal, but is own specific properties will be quite different from Cat. Namely, the Bird class will have the sound and the canFly properties, and the makeSound method too. 
7. The HouseCat class will extend the Cat class, and it will have its own houseCatSound as its special property. Additionally, it will override the makeSound() method from the Cat class, but it will do so in an interesting way. If the makeSound() method, on invocation, receives a single option argument - set to true, then it will run super.makeSound() - in other words, run the code from the parent class (Cat) with the addition of running the console.log(this.houseCatSound). Effectively, this means that the makeSound() method on the HouseCat class' instance object will have two separate behaviors, based on whether we pass it true or false. 
8. The Tiger class will also inherit from Cat, and it will come with its own tigerSound property, while the rest of the behavior will be pretty much the same as in the HouseCat class. 
9. Finally, the Parrot class will extend the Bird class, with its own canTalk property, and its own makeSound() method, working with two conditionals: one that checks if the value of true was passed to makeSound during invocation, and another that checks the value stored inside this.canTalk property.  

Below is the soda code that we will write before building the program:
```js
class Animal {
    // constructor: color, energy
    // isActive()
        // if energy > 0, energy -=20, console log energy
        // else if energy <= 0, sleep()
    // sleep()
        // energy += 20
        // console.log energy
}

class Cat extends Animal {
    // constructor: sound, canJumpHigh, canClimbTrees, color, energy
    // makeSound()
        // console.log sound
}
class Bird extends Animal {
    // constructor: sound, canFly, color, energy
    // makeSound()
        // console.log sound
}

class HouseCat extends Cat {
    // constructor: houseCatSound, sound, canJumpHigh, canClimbTrees, color, energy
    // makeSound(option)
        // if (option)
            // super.makeSound()
        // console.log(houseCatSound)
}

class Tiger extends Cat {
    // constructor: tigerSound, sound, canJumpHigh, canClimbTrees, color, energy
    // makeSound(option)
        // if (option)
            // super.makeSound()
        // console.log(tigerSound)
}

class Parrot extends Bird {
    // constructor: canTalk, sound, canJumpHigh, canClimbTrees, color, energy
    // makeSound(option)
        // if (option)
            // super.makeSound()
        // if (canTalk)
            // console.log("talking!")
}
```

Here is the full code:

```js
class Animal {
    constructor(color = 'yellow', energy = 100) {
        this.color = color;
        this.energy = energy;
    }
    isActive() {
        if(this.energy > 0) {
            this.energy -= 20;
            console.log('Energy is decreasing, currently at:', this.energy)
        } else if(this.energy == 0){
            this.sleep();
        }
    }
    sleep() {
        this.energy += 20;
        console.log('Energy is increasing, currently at:', this.energy)
    }
    getColor() {
        console.log(this.color)
    }
}

class Cat extends Animal {
    constructor(sound = 'purr', canJumpHigh = true, canClimbTrees = true, color, energy) {
        super(color, energy);
        this.sound = sound;
        this.canClimbTrees = canClimbTrees;
        this.canJumpHigh = canJumpHigh;
    }
    makeSound() {
        console.log(this.sound);
    }
}

class Bird extends Animal {
    constructor(sound = 'chirp', canFly = true, color, energy) {
        super(color, energy);
        this.sound = sound;
        this.canFly = canFly;
    }
    makeSound() {
        console.log(this.sound);
    }
}

class HouseCat extends Cat {
    constructor(houseCatSound = "meow", sound,canJumpHigh,canClimbTrees, color,energy) {
        super(sound,canJumpHigh,canClimbTrees, color,energy);
        this.houseCatSound = houseCatSound;
    }
    makeSound(option) {
        if (option) {
            super.makeSound();
        }
        console.log(this.houseCatSound);
    }
}

class Tiger extends Cat {
    constructor(tigerSound = "Roar!", sound,canJumpHigh,canClimbTrees, color,energy) {
        super(sound,canJumpHigh,canClimbTrees, color,energy);
        this.tigerSound = tigerSound;
    }
    makeSound(option) {
        if (option) {
            super.makeSound();
        }
        console.log(this.tigerSound);
    }
}

class Parrot extends Bird {
    constructor(canTalk = false, sound,canFly, color,energy) {
        super(sound,canFly, color,energy);
        this.canTalk = canTalk;
    }
    makeSound(option) {
        if (option) {
            super.makeSound();
        }
        if (this.canTalk) {
            console.log("I'm a talking parrot!");
        }
    }
}

var fiji = new Parrot(false); // we're passing `false` to the constructor so that fiji can't talk
var polly = new Parrot(true); // we're passing `true` to the constructor so that polly can talk

fiji.makeSound(); // undefined
fiji.makeSound(true); // chirp

polly.makeSound(); // I'm a talking parrot!
polly.makeSound(true); // chirp, I'm a talking parrot!

polly.color; // yellow
polly.energy; // 100

polly.isActive(); // Energy is decreasing, currently at: 80

var penguin = new Bird("shriek", false, "black and white", 200); // setting all the custom properties
penguin; // Bird {color: 'black and white', energy: 200, sound: 'shriek', canFly: false }

penguin.sound; // 'shriek'
penguin.canFly; // false
penguin.color; // 'black and white'
penguin.energy; // 200
penguin.isActive(); // Energy is decreasing, currently at: 180

var leo = new HouseCat();

// leo, no purring please:
leo.makeSound(false); // meow
// leo, both purr and meow now:
leo.makeSound(true); // purr, meow

var cuddles = new Tiger();
cuddles.makeSound(false); // Roar!
cuddles.makeSound(true); // purr, Roar!
```

# Advanced JS Features:

## De-structuring:

To understand what de-structuring is, imagine a folder that resembles and array/object. When we de-structure something we move an item from one array to another. The original item still exists on your original array/object.

![Screenshot 2022-12-10 124851](https://user-images.githubusercontent.com/67701001/206851349-bddecf19-d4ac-4736-a7e1-d1b625b1d7ee.png)

```js
let {PI} = Math;
```

## For Loops & Objects:
It's important to know that a for of loop cannot work on an object directly, since an object is **not iterable**. Contrary to objects, arrays are iterable. 
```js
const car = {
    speed: 100,
    color: "blue"
}

for(prop of car) {
    console.log(prop)
}
// Uncaught TypeError: car is not iterable

const colors = ['red','orange','yellow']
for (var color of colors) {
    console.log(color);
}

```
### Object methods:
We first need to review three built-in methods: ```Object.keys()```, ```Object.values()```, and ```Object.entries()```.

```js
// Object.keys()
const car2 = {
    speed: 200,
    color: "red"
}
console.log(Object.keys(car2)); // ['speed','color'].

// Object.values()
const car3 = {
    speed: 300,
    color: "yellow"
}
console.log(Object.values(car3)); // [300, 'yellow']

// Object.entries()
const car4 = {
    speed: 400,
    color: 'magenta'
}
console.log(Object.entries(car4));
// [ ['speed', 400], ['color', 'magenta'] ]
```

We now have all the ingredients that you need to loop over any object's own property keys and values.

Here's a very simple example of doing just that:
```js
var clothingItem = {
    price: 50,
    color: 'beige',
    material: 'cotton',
    season: 'autumn'
}

for(key of Object.keys(clothingItem)){
    console.log(keys, ":", clothingItem[key])
}
```

## Template literals:
Template literals are an alternative way of working with strings, which was introduced in the ES6 addition to the JavaScript language. Consider the following:
```js
let greet = "Hello";
let place = "World";

// ES5 strings:
console.log(greet + " " + place + "!");

// ES6 strings:
console.log(`${greet} ${place} !`)
```

## Data Structures:

In JS we have a couple of different data structures, Arrays, Objects, Maps and Sets. 

### Arrays:
Arrays in JavaScript come with a handy method that allows you to loop over each of their members. 
```js
const fruits = ['kiwi','mango','apple','pear'];
function appendIndex(fruit, index) {
    console.log(`${index}. ${fruit}`)
}
fruits.forEach(appendIndex);

const veggies = ['onion', 'garlic', 'potato'];
veggies.forEach( function(veggie, index) {
    console.log(`${index}. ${fruit}`);
});
```

Another very useful method on the array is the filter() method. It filters your arrays based on a specific test. Those array items that pass the test are returned.

```js
const nums = [0,10,20,30,40,50];
nums.filter( function(num) {
    return num > 20;
});
```

The map method is used to map each array item over to another array's item, based on whatever work is performed inside the function that is passed-in to the map as a parameter. 
```js
[0,10,20,30,40,50].map( function(num) {
    return num / 10
})
```

### Objects:
The example below demonstrates how to use the object data structure to complete a specific task. This task is to convert an object to an array:
```js
const result = [];
const drone = {
    speed: 100,
    color: 'yellow'
}
const droneKeys = Object.keys(drone);
droneKeys.forEach( function(key) {
    result.push(key, drone[key])
})
console.log(result)
```

### Maps:
A map can feel very similar to an object in JS. However, it doesn't have inheritance. No prototypes! This makes it useful as a data storage.\
```js
let bestBoxers = new Map();
bestBoxers.set(1, "The Champion");
bestBoxers.set(2, "The Runner-up");
bestBoxers.set(3, "The third place");

console.log(bestBoxers);

// Get Specific value:
bestBoxers.get(1);
```
Here's the console output:  
```js
Map(3) {1 => 'The Champion', 2 => 'The Runner-up', 3 => 'The third place'}
```

### Sets:
A set is a collection of unique values. To build a new set, you can use the Set constructor. The Set constructor can, for example, accept an array.

This means that we can use it to quickly filter an array for unique members.
```js
const repetitiveFruits = ['apple','pear','apple','pear','plum', 'apple'];
const uniqueFruits = new Set(repetitiveFruits);
console.log(uniqueFruits);
```

## Spread & Rest Operators:

Using the spread operator, it's easy to concatenate arrays and objects:
```js
// Arrays
const fruits = ['apple', 'pear', 'plum']
const berries = ['blueberry', 'strawberry']
const fruitsAndBerries = [...fruits, ...berries] // concatenate
console.log(fruitsAndBerries); // outputs a single array

// Objects
const flying = { wings: 2 }
const car = { wheels: 4 }
const flyingCar = {...flying, ...car}
console.log(flyingCar) // {wings: 2, wheels: 4}

// Add data without using .push():
let veggies = ['onion', 'parsley'];
veggies = [...veggies, 'carrot', 'beetroot'];
console.log(veggies);

// Copy
const car1 = {
    speed: 200,
    color: 'yellow'
}
const car 2 = {...car1}

car1.speed = 201

console.log(car1.speed, car2.speed)
```

# JavaScript In The Browser:

## Modules:
In JS we have things called modules. Modules are stand alone code that can be re-used again and again. We can add and remove them to our program and things will still work.

When genrting and HTML file, we would usually use a script tag as follows:
```html
<script type='text/javascript'></script>
```

How ever in ES6 we can use modules:
```html
<script type="module">
        import {informalGreeting, formalGreeting} from "./greetings.js";
        informalGreeting("Jane");
</script>
```

The JS looks as follows:
```js
export const informalGreeting = (person) => {
    console.log(`Hello ${person}`);
}

export const formalGreeting = (person) => {
    console.log(`Good Day ${person}`);
}

const greeting = () => {
    console.log("Howdy!");
}

export default greeting;
```

## JS DOM Manipulation:

The DOM or Document Object Model, is a tree structure that maps out the HTML structure of a web app.

![Screenshot 2022-12-11 124008](https://user-images.githubusercontent.com/67701001/206898956-3ff4abce-f55c-40c1-b106-f8be123351cf.png)

We can make changes to the DOM in dev tools of your browser. Please note that these changes are only applicable to the local copy of the web page and when you reload the page you will get the original web page again.

### Selectors:

JS selectors work with the document object. This returns the object stored in the browsers memory. Below is an example of selecting a paragraph on your page.
```js
document.querySelector('p');
```

To select all the elements of a specific type on a web page we use the ```querySelectorAll``` method.
```js
document.querySelectorAll('p');
```

There are a multitude of selectores, i.e. ```getElementById```, ```getElementsByClassName``` etc.

### Evet Handling:
We use event listeners to wait for actions from the user, i.e. when a user clicks a button.

```js
const target = document.querySelector("body");

function handleClick(){
  console.log("Clicked the body");
}

target.addEventListner('click', handleClick);
```

We can add the event listener directly to an HTML element.
```html
<button onclick='handleClick()'>Click Me</button>
```

## JSON:
Around 2001, Douglas Crockford came up with a data interchange format based on JavaScript objects. The name given to this format was JSON, which is JavaScript Object Notation.

The two major reasons for the JSON format becoming the dominant data interchange format that it is today is two-fold:
 - First, it's very lightweight, with syntax very similar to "a stringified JavaScript object". You'll learn more about the specifics of this later.
 - Second, it's easier to handle in JavaScript code, since, JSON, after all, is just JavaScript.

Besides being a data interchange format, JSON is also a file format. It's not uncommon to access some third-party data from a third-party website into our own code in the form of a json file.

It's all about getting stringified JSON data from a server, converting ("parsing") that data into JS objects in your own code, working with the converted data in your own code, and perhaps even stringifying the result into JSON, so that this data is then ready to, for example, be sent back to a server after your code has processed it locally.

Here is an example of a stringified JSON object:
```js
'{"color":"red", "nestedObject": { "color": "blue" } }' 
```

JSON is just an object represented as a string.

Here we are going to convert a JSON object to a JS object:
```js
const jsonStr = '{"greeting":"Hi"}';
JSON.parse(jsonStr);

const aPlainObj = JSON.parse(jsonStr);

console.log(aPlainObj.greeting);
```

Doing the revers as follows:
```js
const data = {
  firstName: "John",
  lastName: "Doe",
  greeting: "Hi"
};

JSON.stringify(data);
```