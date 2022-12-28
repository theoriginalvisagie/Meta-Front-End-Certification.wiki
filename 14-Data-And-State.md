# Dynamic Events:

With events we can dictate how our app reacts with mouse clicks, data changes etc. We can use events to determine the outcome of how app responds when a user interacts with it.

## Types Of Events:
There are tons of events in JS/HMLT, below are just a few:

 - User actions such as clicking a button or hovering over an element
 - Loading or unloading a page
 - Focusing or blurring an element
 - Submitting a form
 - Resizing the window
 - Scrolling the page
 - Dragging and dropping an element

When you work in any programming environment, language, or framework, you are bound to write code that throws errors, for a variety of reasons.

Sometimes it's just about writing the wrong syntax. Other times it's about not thinking of all the possible scenarios and all the possible ways that things can go wrong in your code.

To handle a TypeError, you can update the code with a try...catch block that instructs the code to continue running after the error is encountered:
```js
try {
    (5).toUpperCase();
} 
catch(e) {
    console.log(`Oops, you can't uppercase a number. 
        Trying to do it resulted in the following`, e);
}
```

## Event Handle:

WHen we speak about event handling we are referring to what happens in your app when a user interactes with different things. Here is some code that when your mouse hover over a button, it `console.log()' "Mouse Over":
```jsx
function Btn(){
    const clickHandler = () => console.log("Mouse Over");
    <button onMouseOver={clickHandler}>Click Me</button>
}
```

There are 2 steps we need to take when adding event listeners to elements.
 - "Plug into" HTML element on which to listen for an event.
 - Use addEventListener method on the document object.

# Data & Events:

When working with data we need to take into consideration how to keep it up to date and dynamic. Fortunately there are a couple of ways we can do this.

## Parent-child Data Flow:

Consider the following, you have built an online store and need to make sure that certain data, such as discounts can be updated dynamically. Here is how we will do it:

`Promo Component`
```jsx
const data = {
  heading = "99% off all items!"
  callToAction = "Everything ,must go!"
}

function Promo(){
  return(
    <div>
      <PromoHeading 
        heading={data.heading}
        callToAction={data.callToAction}
      />
    </div>
  );
}
```

`PromoHeading Component`
```jsx
function PromoHeading(props){
  return(
    <h1>{props.heading}</h1>
    <h2>{props.callToAction}</h2>
  );
}
```

In React, data flow is a one-way street. Sometimes it's said that the data flow is unidirectional. Put differently, the data in React flows from a parent component to a child component. The data flow starts at the root and can flow to multiple levels of nesting, from the root component (parent component) to the child component, then the grandchild component, and further down the hierarchy.

The two main benefits of this unidirectional data flow are that it allows developers to:
 - comprehend the logic of React apps more quickly and 
 - simplify the data flow. 

All the data in React can be divided into **props** data and **state** data. Props data is data outside the components that it receives and works with but cannot mutate. State data is data inside the components that it controls and can mutate.

The prop data are belongs to the parent that renders the components. The state data belongs to the component itself.

## Hooks:

One key benefit of hooks is that they solve the problem of unnecessary code reuse across components. Hooks are functions that were introduced in React version 16.8. They let you hook into React state and lifestyle features from components.

Let’s say you have a component with an input text field. The user can type into this text field. The component needs to keep track of what the user types within this text field. You can add state and use the useState hook, to hold the string.

As the user keeps typing, the local state that holds the string needs to get updated with the latest text that has been typed.
```jsx
import { useState } from 'react';

export default function InputComponent() { 
  const [inputText, setText] = useState('hello'); 

  function handleChange(e) { 
    setText(e.target.value); 
  } 

  return ( 
    <> 
      <input value={inputText} onChange={handleChange} /> 
      <p>You typed: {inputText}</p> 
      <button onClick={() => setText('hello')}> 
        Reset 
      </button> 
    </> 
  ); 
} 
```

Keep in mind that the inputText here is local state and is local to the InputComponent. This means that outside of this component, inputText is unavailable and unknown. In React, state is always referred to the local state of a component.

## State:
It helps to think of State as a component's internal data that determines the current behavior of a component. It's often used to store data that affects the behavior of a component. States is important because it allows components to stay in sync with each other and ensure that your app behaves as intended, for example, if one component updates its State, all other components that depend on that state will automatically update too.

Below is an example of what stateless & stateful component:
```jsx
//Stateless
function App(){
  return <h1>A stateless Component</h1>
}

//Stateful
function App(){
  const[word,setWord] = React.useState("hello");
  return(
    <div>
      <h1>A sate value: {word}</h1>
    </div>
  );
}
```
Hooks allow developers to hook into some otherwise inaccessible functionality. For example, to access the State object you would use the useState hook.

## Managing State:
As for React applications grow in complexity, so too can the complexity of managing state across components. As a result, we need a way to manage state in our application. The question arises about how can we pass data between sibling components.

Prop drilling is a commonly used term to describe having to pass Stage 3 props in several layers of components, from the parent to the child, to the grandchild, and so on.

Here is a very simple app that focuses on the process of props passing through several components:
```jsx
function Main(props) { 
  return <Header msg={props.msg} />; 
};

function Header(props) { 
  return ( 
    <div style={{ border: "10px solid whitesmoke" }}> 
      <h1>Header here</h1> 
      <Wrapper msg={props.msg} /> 
    </div> 
  ); 
};

function Wrapper(props) { 
  return ( 
    <div style={{ border: "10px solid lightgray" }}> 
      <h2>Wrapper here</h2> 
      <Button msg={props.msg} /> 
    </div> 
  ); 
};

function Button(props) { 
  return ( 
    <div style={{ border: "20px solid orange" }}> 
      <h3>This is the Button component</h3> 
      <button onClick={() => alert(props.msg)}>Click me!</button> 
    </div> 
  ); 
};

function App() { 
  return ( 
    <Main  
      msg="I passed through the Header and the Wrapper and I reached the Button component"  
    /> 
  ); 
}; 

export default App;
```

## State Management:
While passing props helps to manage states, it is like taking a bus and going through each stop before you get off at the end. In comparison, using the context API is like teleporting to your destination instantly. It's a way to bypass the redundant passing of data through multiple levels of components.

![Screenshot 2022-12-28 144356](https://user-images.githubusercontent.com/67701001/209814193-11f338f6-529c-4522-a8ed-f1d3c4eadb6f.png)

The distinction between stateful and stateless components is that a stateful component holds states as internal data and its state changes based on the way that the app is built; often as a result of user actions. A stateless component however, doesn't store states and any changes must be inherited through props. 

Use stateless components when your component doesn't need to maintain its own state in order to work. Use stateful components when your component does need to maintain its own state in order to work.