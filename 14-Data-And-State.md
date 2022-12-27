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