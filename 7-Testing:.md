# Different JS Environments:

There are a ton of different JS environments such as node and NPM. When node.js came out it transformed JavaScript into both a front-end and back-end technology. We can now write full-stack JavaScript applications.

Node.js comes with a package manager known as NPM. This allows us to use multiple different packages with JavaScript.

We interact with Node.js and NPM through the command line.

To install node visit [https://nodejs.org/](https://nodejs.org/).

# Testing:

We need to make sure that the code we write works properly, this is where testing comes in. We can either test our code manually or automatically. 
Let's look at an example by writing a concat function that joins two string.
```js
function concatStrings(strA. strB){
  return strA + strB;
}

concatStrings("abc","def");
```

We can add comments to show what we are expecting from the out put of our function.
```js
concatStrings("abc","def"); // Expect "abcdef".
concatString(1,2);// Expect "12".
```

There are a lot of testing frameworks available, this helps us by not having to write a ton of comments. An example is the JEST framework. Below is an example of how we would use JEST to write a test for our ```concatTwoStrings``` function.
```js
expect(concatTwoStrings("abc","def").toBe("abcdef"));
```

When a test is passed it is said to be **Green** and when it fails it is said to be **Red**. You might encounter that your code returns both green and red tests and we use this a guide to improve our code.

This is all know as Test Driven Development or TDD.
1. Write failing test.
2. Re-write code to pass.
3. Optimize code without changing it's results.

## Types Of Testing:

There are different types of testing we can use, _e2e_, _integration_ and _unit_ testing.
|Test|Use|Frameworks|
|----|---|----------|
| e2e | Tries to imitate how a user might interact with your app. | WebDriverJS, Protractor, Cypress|
| integration | How separate parts of your app work together. | React Testing Library, Enzyme |
| unit | Testing the smallest unit of your app in isolation. | JEST |

# JEST

JEST is a library we use to test our JavaScript. JEST supports code coverage and mocking as well as snapshot testing.

## Installing JEST:

Run the following command:
```cmd
 npm install --save-dev jest
```

Wait for it to download and intall the files then head over to ```package.json```.

In the part that says "tests" replace the text with "jest".

Below is an example of writing code and testing it.

_addFive.js_
```js
function addFive(val){
    return val + 5;
};

module.exports = addFive;
```
_addFive.test.js_
```js
const { default: TestRunner } = require("jest-runner");
const addFive = require("./addFive");

test("return the number plus 5", () => {
    expect(addFive(1)).toBe(6);
});
```

Run ```npm run test``` in the command line to test your funciton.
