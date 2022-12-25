# Intro To React:

React is a declarative, efficient, and flexible JavaScript library for building user interfaces. It lets you compose complex UIs from small and isolated pieces of code called “components”.

Most websites are built off of components, a bunch of components put together form a more complex structure of components which in turn forms a web page.

![Screenshot 2022-12-23 121729](https://user-images.githubusercontent.com/67701001/209318168-46cd0101-b3ba-4e4e-815a-4423a8a9ddfc.png)

React makes use of what we call **state**. State is the values of all variables your app is working with at any given point in time.

There are tons of React based apps, Facebook, Instagram and Netflix are just a few of them out there.

React apps are built using modern JavaScript features, which are commonly known as ES6. Developers use React to develop Singe Page Applications. And you can also develop mobile applications with React Native.

React is a UI library, and you will encounter that many times you will need to add other packages to your React application. A package in JavaScript contains all the files needed for a module. To install these packages effectively and manage their dependencies you can use a package manager like NPM (Node Package Manager).

You can install npm by installing Node.js, which will then automatically install npm.

## Modules:

Modules can help you to save and access your code in a more structured way, and in this reading, you'll learn about some foundational concepts of working with JavaScript modules.

In JavaScript, a module is simply a file.

The purpose of a module is to have more modular code, where you can work with smaller files, and import and export them so that the apps you build are more customizable and have more composable parts.

A module can be as simple as a single function in a separate file.

Say that you have a file named `addTwo.js` that contains only the below code.
```js
function addTwo(a, b) {
    console.log(a + b);
}
```

How would you make this file a JavaScript module?

All that you would need to do to make it a JavaScript module is use the export syntax.

There is more than one way to export a module in JavaScript. While all the various syntactical differences are not listed, here are a few examples that will cover all the ways that the importing and exporting of JavaScript modules.

You can have **one default export** per JavaScript module.

Using the above `addTwo.js` file as an example, here are two ways to perform a default export:
```js
export default function addTwo(a, b) {
    console.log(a + b);
}
```
Here's an alternative syntax:
```js
function addTwo(a, b) {
    console.log(a + b);
}

export default addTwo;
```

**Named exports** are a way to export only certain parts of a given JavaScript file.

In contrast with default exports, you can export as many items from any JavaScript file as you want.

In other words, there can be only one default export, but as many named exports as you want.

```js
export function addTwo(a, b) {
    console.log(a + b);
}

export function addThree(a + b + c) {
    console.log(a + b + c);
}

/*===============[OR]===============*/

function addTwo(a, b) {
    console.log(a + b);
}

function addThree(a + b + c) {
    console.log(a + b + c);
}

export { addTwo, addThree };
```

Just like when exporting modules in JavaScript, there are several ways to **import** them. The exact syntax depends on how the module was exported.

Say that you have two modules in a folder. The first module is `addTwo.js` and the second module is `mathOperations.js`. You want to import the `addTwo.js` module into the `mathOperations.js` module.

```js
// addTwo.js module:
function addTwo(a, b) {
    console.log(a + b);
}

export default addTwo;
```

```js
import addTwo from "./addTwo";

// the rest of the mathOperations.js code goes here
```

## Additional Resources:
 - [nodejs.org](https://nodejs.org/en/)
 - [npmjs.com](https://www.npmjs.com/)
 - [reactjs.org](https://reactjs.org/)
 - [create-react-app](https://create-react-app.dev/)

## React in VS Code:
In VS Code, click on View, Terminal to open the built-in terminal.

```npm
npm init react-app firstapp
```

If you follow the suggestions from the above output, you'll run: `cd firstapp`, and then `npm start`.

Opening a browser with the address bar pointing to `http://localhost:3000/`, will show the page in your browser.

## Components:

React is largely driven by components. Components are reusable pieces of code that can be used multiple times and easily inserted anywhere you need them. A key advantage is that many developers can work on the same code without interfering with the other.

![Screenshot 2022-12-23 164156](https://user-images.githubusercontent.com/67701001/209353662-876a991f-aeaa-4211-afbf-5d5a5141479c.png)

React components work similar to JavaScript functions. In React there are two types of components, _Functional_ and _Class_ components.

```jsx
// Functional
function Welcome(){
  return <h1>"Hello"</h1>
};

// Class
class Welcome extends React.Componenet
{
  render(){
    return <h1>"Hello"</h1>
  };
};
```

Every React App must contain one component and it is referred to as the _root_ component.

![Screenshot 2022-12-23 165022](https://user-images.githubusercontent.com/67701001/209355059-cf86095d-e680-4cb0-bc2f-81613ca763fe.png)

React is scripted using JSX, JSX is just a syntax extension to JavaScript. JSX looks similar to HTML. You can think of JSX as a combination between HTML and JavaScript.

To Create a new Component. We create a file with the component name, i.e. `Heading.js`. All component names need to be capitalized. Inside `App.js` declare a function called `Heading()` as in the example below.

```jsx
function Heading(){
  let Title = "This is some heading text";
  return (
    <h1>{title}</h1>
  );
};
```

## Creating React Components:

Navigate to a folder you wish to use for your React App and run the following code in the terminal inside VS Code:
```bash
npm init react-app
```

Once the app has finished building you can run `npm start` to start the app.

We are going to work in the `src` folder. Open up the `App.js` file and remove all the code within the `App()` function. If you save your code you will see that your app is now blank.

We then add a function called `Header()`:
```jsx
function Header(){
  return <h1>Hello World</h1>;
};
```

After that we have to call our `Header()` function inside the `App()` function for it to appear on screen:
```jsx
function App() {
  return <Header/>;
}
```

## Folder Structure:

Whenever you create a new React App, it builds and creates a bunch of default folders and files. On the top level we have the following folders:
 - node_modules: This is a "repo" for all the modules in the app.
 - public: Assets that get displayed to the users. `index.html1 is the important file
 - src: All components and files for the app to function.

## Importing Components:

We can create our components in a folder we create called `components` within the `src` folder. We can think of our JS files as _Modules_. We have two types of exports, _Default exports_ and _Named exports_. Default exports are used when the function name is the same as the file name and named exports are used when you want to export different functions within a file.

Modules are a combination of components.

We need to import our components in order for us to use them. Below is a simple example;
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';

import App from './App'

```

# Component Use & Styling:

## Props:

Just as in JavaScript where we pass parameters into the function we can do the same in React:
```jsx
function Header(props){
  render(
    <h1>{this.props}</h1>
  );
};
```

Props allow you to pass data from one component to another. Below is an example:

`index.js`
```jsx
ReactDOM.createRoot(
  document.querySelctor("#root")
).render(<App title="Welcome" />)
```

`App.js`
```jsx
export function App(props){
  return (
    <h1>{props.title}</h1>
  );
};
```

Props are data objects, this means we can pass a multitude of different data types. We use props to make our app more dynamic.

## JSX:

JSX has an advantage, expressiveness. JSX allows us to write HTML directly inside JavaScript. We an insert specific JSX expressions such as variables and props. Below is some code to showcase this:
```jsx
function Jsxlist(props){
  return(
    <ul>
      <li>{props.name}</li>
      <li>{"he" + "llo"}</li>
      <li>{2 + 4}</li>
      <li>{2 < 1}</li>
    </ul>
  );
};

```

An important part of JSX is, your elements need to wraped inside a top level element:
```jsx
function Header(){
  return(
    <div>
      <h1>{props.name}</h1>
      <h2>{props.name}</h2>
    </div>
  );
};
```

We can either use `<div>` or wat React calls a fragment, `<></>`.

## Props & Children:

There is also a special prop known as `props.children`, which is automatically passed to every component. To understand the concept of `props.children`, consider the following real-life situation: you have a couple of apples, and you have a couple of pears. You'd like to carry the apples some distance, so obviously, you'll use a bag.

It's not a "bag for apples". It's not a "bag for pairs". It's just a bag. Nothing about this bag makes it such that it needs to be referred to as a bag in which you'd only and always carry apples, nor a bag in which you'd only and always carry pears.

In a way, the bag "doesn't care" if it is used to carry apples or pears. Nothing about the bag changes. There are no changes in the bag's material, size, shape, or color - because it can handle apples or pears being carried inside of it, without issues.

Consider the following components:
```jsx
function Apples(props) {
  return (
    <div className="promo-section">
        <div>
            <h2>These apples are: {props.color}</h2>
            </div>
            <div>
            <h3>There are {props.number} apples.</h3>
        </div>
    </div>
  )
}
export default Apples

function Pears(props) {
  return (
    <h2>I don't like pears, but my friend, {props.friend}, does</h2>
  )
}
```

Now, the question is this: Let's say you want to have a Bag component, which can be used to "carry" Apples or Pears. How would you do that?

This is where `props.children` comes in.

You can define a `Bag` component as follows:

```jsx
function Bag(props) {
    const bag = {
        padding: "20px",
        border: "1px solid gray",
        background: "#fff",
        margin: "20px 0"
    }
    return (
        <div style={bag}>
            {props.children}
        </div>
    )
}
export default Bag
```
It adds a wrapping div with a specific styling, and then gives it props.children as its content.

Here's how you'd render the `Bag` component with the `Apples` component as its `props.children`:
```jsx
<Bag children={<Apples color="yellow" number="5" />} />
```

You can even have multiple levels of nested JSX elements, or a single JSX element having multiple children, such as, for example:
```jsx
<Trunk>
    <Bag>
        <Apples color="yellow" number="5" />
        <Pears friend="Peter" />
    </Bag>
</Trunk>
```
So, in the above structure, there's a Trunk JSX element, inside of which is a single Bag JSX element, holding an Apples and a Pairs JSX element.

## Styling JSX Elements:
There are various ways to style JSX elements.

Probably the simplest way to do this is using the link HTML element in the head of the index.html file in which your React app will mount.

The `href` attribute loads some CSS styles, probably with some CSS classes, and then, inside the function component's declarations, you can access those CSS classes using the `className` attribute.

Another way to add CSS styles to components is using inline styles.
```jsx
function Promo(props) {
    return (
        <div className="promo-section">
            <div>
                <h1 style={{color:"tomato", fontSize:"40px", fontWeight:"bold"}}>
                    {props.heading}
                </h1>
            </div>
            <div>
                <h2>{props.promoSubHeading}</h2>
            </div>
        </div>
    );
}

export default Promo;
```

Besides inlining a style object literal, you can also save it in a variable, and then use that variable instead of passing an object literal.

That gives you an updated Promo component, with the styles object saved as a JavaScript variable:
```jsx
function Promo(props) {

const styles = {
    color: "tomato",
    fontSize: "40px"
}

return (
        <div className="promo-section">
            <div>
                <h1 style={styles}>
                    {props.heading}
                </h1>
            </div>
            <div>
                <h2>{props.promoSubHeading}</h2>
            </div>
        </div>
    );
}
```

## Arrow Function:

Arrow functions are a core feature of the ES6 version of JavaScript. One of the main benefits of using arrow functions is its shorter syntax. The following code:
```jsx
function Nav(props) {
    return (
        <ul>
            <li>{props.first}</li>
        </ul>
    )
}
```

Ca be rewritten as follows:
```jsx
const Nav = (props) => {
    return (
        <ul>
            <li>{props.first}</li>
        </ul>
    )
}
```
So, the way to think about this is the following:

 - The arrow itself can be thought of as the replacement for the function keyword. 
 - The parameters that this arrow function accepts are listed before the arrow itself.

## Embedded Expressions:

Embedded expressions allow JavaScript value to be inserted into HTML or React element:
```jsx
function formatName(firstname, lastname){
  return firstname + " " + lastname;
}

const result = <p>{formatName("Jane","Wilson")}</p>;
``` 

We can use these expressions for attributes as well:
```jsx
const url = "photo.jpg";
const result = <img src={url}></img>;
```

## Ternary Expressions In JSX:
A ternary operator in JavaScript uses two district characters: the first one is the question mark, that is, the `?` character. To the left of the `?` character, you put a _condition that you'd like to check for_. 
```js
name == Bob ? "Yes, it is Bob" : "I don't know this person";
```

The above example can be used as follows in JSX:
```jsx
function Example() {
    return (
        <div className="heading">
            <h1>{Math.random() >= 0.5 ? "Over 0.5" : "Under 0.5"}</h1>
        </div>
    );
};
```

Another way to work with an expression in JSX is to invoke a function. Function invocation is an expression because every expression returns a value, and function invocation will always return a value, even when that return value is `undefined`.
```jsx
function Example3() {

    const getRandomNum = () => Math.floor(Math.random() * 10) + 1

    return (
        <div className="heading">
            <h1>Here's a random number from 0 to 10: { getRandomNum() }</h1>
        </div>
    );
};
```