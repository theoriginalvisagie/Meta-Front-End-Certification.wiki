# Setting Up:

JavaScript is known as the programming language of the web. Everything from websites to mobile apps can be built using JavaScript.

## How JS is used in the real world:

Anytime you are using a browser or browsing the internet you are using JavaScript. JS is extremely common in our everyday lives. Your car, coffee machine, phone and so much more will have JS running on it.

One of the only available languages for web development is JavaScript, this adds to it's popularity. The beauty of JS is, you can write both the front-end and back-end in JS. 

# Intro To Programming:

## What is programming?

Put simply, programming is writing a bunch of steps for the computer to execute. A programming language is a communication bridge between us as humans and computers.

Languages like JavaScript is a high level language, meaning it needs to be interpreted first before the computer can understand it.

## JavaScript:

JavaScript or JS is a language that builds interactivity into web pages. It is the language of the web. JS has been the main way to interact with the internet on the client side. By using JS we can build interactive web apps for our users to interact with, such as video players, maps etc. 

On the a server JS can be used to power up websites and connect with databases. We can also use JS to build mobile apps.

## Writing Your First Code:

There are two varieties of comments in JavaScript, single-line comments & multi-line comments:
```js
// this is a comment!

/*
this
is
a
multi-line
comment
*/
```

Comments are empowering because they facilitate communication with your future self or with your team members, allowing you to ask questions about the code, mark the code as "to do", or as "to improve", or just simply explain what a given piece of code does.

In Chrome, with the Developer Tools open, click into the empty space in the console tab, just to the right of the blue > character. You should see a blinking vertical line (also referred to as "the cursor"). The cursor indicates that you can type into the console.

If you type valid JavaScript code, it will be executed, meaning: it will be processed and it might result in some kind of output.

You'll now use the ```console.log``` function to output the words "Hello, World".

To do so, type the following command into the console: 
```js
console.log("Hello, World");
```

You can style the output in the console as well:
```js
console.log("%cHello, World", "color: blue; font-size: 40px");
```

## Variables:
Variables are types of data structures we use to store data in. We declare and initialize a variable once and we can reuse it wherever we need.

We can declare variables in two ways:
```js
//Option 1:
var myName = "John";

//Option 2:
let myName = "John";
```

We can access these variables and print the to screen as follows:
```js
console.log("Hello " + myName);
```

We can take it a step further and assign "Hello" to a variable as well:
```js
let myName = "John";
let greeting = "Hello";

console.log(greeting + " " + myName);
```

## Data Types:
There are 7 primitive data types in JavaScript:
| Data Type | Use | Example | 
|-----------|-----|---------|
| String | text based data| "John" |
| Number | numerical base data| 40 |
| Boolean | Making Decisions | ```true``` or ```false``` |
| Null | Absence of a value||
| Undefined | Undefined value||
| BigInt | More numbers than ```number```||
| Symbol | Unique Identifier | #3745 |

## Operators:

Operators are used to perform operations on variables and data.
### Arithmetic Operators:
| Operator | Meaning | Example |
|----------|---------|---------|
| + | Addition | 2 + 3 |
| - | Subtraction | 3 - 2 |
| / | Division | 35/5 |
| * | Multiplication | 7*4 |
| % | Left over | 11 % 5 |
| += | Addition Assignment | 5 += 2 |
| -= | Subtraction Assignment | 5 -= 2 |

### Comparison Operators:
| Operator | Meaning | Example |
|----------|---------|---------|
| < | Greater Than | 3 > 2 |
| > | Less Than | 2 < 3 |
| == | Equal To | 5 == 5 |
| != | Not Equal To | 5 != 6 |
| === | Strict Equality | 5 === "5" |
| !== | Strict Inequality | 5 !== "5" |

### Logical Operators:
| Operator | Meaning | Example |
|----------|---------|---------|
| ```&&``` | Checks both conditions to be true | ```a > 5 && a < 10``` |
| ``` \|\| ``` | Checks at least on condition to be true | ```a > 5 \|\| a < 10``` |
| ```!``` | Returns false if result is true | ```!(a > 5)``` |

# Conditionals and Loops:

Every day we make discissions. If it rains we take an umbrella, if it doesn't rain then we don't take an umbrella.

## If Statments:
Within an _IF_ statement, the code within the block will only be executed if the condition is met. i.e.

```js
let myNum = 5;

if(muNum > 5){
  conosle.log("The number is greater than five.");
}else{
  conosle.log("The number is not greater than five.");
}
```

We can use the conditional operators in the previous heading to check if statements.

## Switch Statements:
If there are a lot of possible outcomes, it is best practice to use a switch statement because it is easier less verbose. Being easier to read, it is easier to follow the logic, and thus reduce cognitive load of reading multiple conditions.

```js
switch(light) {
   case 'green':
       console.log("Drive");
       break;
   case 'orange':
       console.log("Get ready");
       break;
   case 'red':
       console.log("Don't drive");
       break;
   default:
       console.log('The light is not green, orange, or red');
       break;
}
```

## Loops:

We use loops to minimize code that we find we are repeating.
```js
let counter = 10;

while(counter > 0){
  console.log(counter);
  counter--;
}

if(counter == 0){
  console.log("Happy New Year");
}

for(let i = 10; i >= 0; i--){
    console.log(i);
    if(i == 0){
        console.log("Happy New Year");
    }
}
```