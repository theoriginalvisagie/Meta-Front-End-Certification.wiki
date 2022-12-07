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
```