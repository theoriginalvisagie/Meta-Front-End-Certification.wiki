# Arrays, Objects And Functions:

## Functions:
Functions are a specific set of stored instructions that we can call time and time again. A very important programming principle is DRY, **Don't Repeat Yourself**. If you find that you are repeating code the whole time it should probably be turned into a function.

```js
function addTowNumbers(){
  var a = 10;
  var b = 20;
  var c = a + b;
  console.log(c);
}
addTwoNumbers();//Here we call/invoke the function.
```

To make a function more dynamic, we try and stay away from hard coding variables:
```js
function addTowNumbers(a,b){
  var c = a + b;
  console.log(c);
}
addTwoNumbers(5,4);
addTwoNumbers(6,4);
addTwoNumbers(2,9);
```

## Arrays:
Arrays are a collection of stored data. We use arrays to store a large amount of data, this helps us write less code as we do not have to define a variable for every piece of data we have.

Arrays are _zero_ indexed, meaning that the first bit of data is stored at index zero ```myArray[0]```. The index's are numbers that tell us in which position each bit of data is.

![arrays](https://user-images.githubusercontent.com/67701001/205995303-a5f24d5a-4ba1-49f3-840e-cdee8d508fdd.png)

```js
var train1 = ["wheat","barley","potato","salt","rocks"];

for(let i = 0; i <= train1.length; i++){
  console.log(train1[i] + " is stored at index " + i);
}

```

## Arrays and Functions:
Here is an example of how we would use an array and a function together.
```js
function listArrayItems(arr) {
    for (var i = 0; i < arr.length; i++) {
        console.log(i, arr[i])
    }
}
var colors = ['red', 'orange', 'yellow', 'green', 'blue', 'purple', 'pink'];
listArrayItems(colors);
```

## Objects:

Objects are a way we can have a lot of data that is related in one place, "Object". For instance if you are building a game and one of the characters is a store manger, rather than declaring variables for every single trait the character might have we can declare an object that has everything stored inside of it.

Sometimes, an entire object can be immediately built, using the object literal syntax, by specifying the object's properties, delimited as key-value pairs.
```js
var storeManager = {}

storeManager.socialSkills = 50;
storeManager.streetSmarts = 50;
storeManager.health = 30;
storeManager.greaating = "Let's make some money!";
```

Objects can be described as collections of related properties. 

We can build objects in the following was as well.
```js
var storeManager = {
  socialSkills: 50,
  streetSmarts: 50,
  health: 30,
  greaating: "Let's make some money!"
}

// Adding properties to the object:
storeManager.nextAchievement = "Open a new store";

// Access Object Properties
console.log(storeManager.health);
```

There is an alternative syntax to the dot notation we used up until this point.

This alternative syntax is known as the brackets notation.

To understand how it works, it's best to use an example, so we'll go through the process of coding the house2 object again, in the same way that we did with the dot notation, only this time, we'll use the brackets notation.
```js
var house2 = {};

house2["rooms"] = 4;
house2['color']= "pink";
house2["priceUSD"] = 12345;

console.log(house2); 
// Output: {rooms: 4, color: 'pink', priceUSD: 12345}
```

There's one really useful thing that bracket notation has but is not available in the dot notation: It can evaluate expressions.
To understand what that means, consider the following example:
```js
var arrOfKeys = ['speed', 'altitude', 'color'];
var drone = {
    speed: 100,
    altitude: 200,
    color: "red"
}

for (var i = 0; i < arrOfKeys.length; i++) {
    console.log(drone[arrOfKeys[i]])
}

/* Output
* 100
* 200
* red
*/
```

We can add new key-value pairs to existing objects using the dot notation and the assignment operator. ​These are known as properties, and can take many data types, including functions.
```js
var car = {};​

car.color = "red";​

car.turnKey = function() { ​
  console.log('engine running'); ​
}

car.lightsOn = function() {
    console.log("The lights are on.")
}

console.log(car);
car.turnTheKey();
car.lightsOn()
```
Remember that all the key-value pairs in an object are referred to simply as properties. However, if I want to differentiate between the properties that can be executed, then I refer to such properties as methods.

The out put of the code block above will be as follows:
```
{ mileage: 98765, color: 'red' }
{
  mileage: 98765,
  color: 'red',
  turnTheKey: [Function (anonymous)],
  lightsOn: [Function (anonymous)]
}
The engine is running
The lights are on.
```