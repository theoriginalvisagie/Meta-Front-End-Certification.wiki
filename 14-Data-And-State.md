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

