# Intro:

Hooks can actually simplify your applications greatly and introduce performance gains that can make your code more readable and easier to manage, as well as your code more shareable and reusable. Up until this point we have been using hoods. One of the hooks that we have been using is the `useState` hook.

## useState:

The use state hook allows you to work with state in components. COnsider the code below:
```jsx
export default function App(){
  const [restaurantName, setRestaurantName] = useState("Lemon");
  return(
    <h1>{restaurantName}</h1>
  );
};
```

On the second line we have a `const` variable that has two destructured variable within it. The `restaurantName` vairable holds the text value that we will use to set the name of the restaurant. The `setRestaurantName` variable holds the function that we are going to use to update the `restaurantName` variable.

To expand on the above code we need a way to trigger the state change to set the name of our restaurant. WE can add a `<button>` element with an `onClick` event.

```jsx
export default function App(){
  const [restaurantName, setRestaurantName] = useState("Lemon");

  function updateRestaurantName(){
    setRestaurantName("Little Lemon");
  };

  return(
    <h1>{restaurantName}</h1>
    <button onClick={updateRestaurantName}>Update Name<button/>
  );
};
```

We can use state to update objects as well. The suggested approach for updating the state object in React when using `useState` is to copy the state object and then update the copy.

This usually involves using the spread operator (`...`).
```jsx
import { useState } from "react"; 
 
export default function App() { 
  const [greeting, setGreeting] = useState({ greet: "Hello, World" }); 
  console.log(greeting, setGreeting); 
 
  function updateGreeting() { 
    const newGreeting = {...greeting}; 
    newGreeting.greet = "Hello, World-Wide Web"; 
    setGreeting(newGreeting); 
  } 
 
  return ( 
    <div> 
      <h1>{greeting.greet}</h1> 
      <button onClick={updateGreeting}>Update greeting</button> 
    </div> 
  ); 
} 
```

Now, let’s use a more complex object to update state.

The state object now has two properties: greet and location.

The intention of this update is to demonstrate what to do when only a specific property of the state object is changing, while keeping the remaining properties unchanged:
```jsx
import { useState } from "react"; 
 
export default function App() { 
  const [greeting, setGreeting] = useState( 
    { 
        greet: "Hello", 
        place: "World" 
    } 
  ); 
  console.log(greeting, setGreeting); 
 
  function updateGreeting() { 
    setGreeting(prevState => { 
        return {...prevState, place: "World-Wide Web"} 
    }); 
  } 
 
  return ( 
    <div> 
      <h1>{greeting.greet}, {greeting.place}</h1> 
      <button onClick={updateGreeting}>Update greeting</button> 
    </div> 
  ); 
} 
```

The reason this works is because it uses the previous state, which is named prevState, and this is the previous value of the greeting variable. In other words, it makes a copy of the prevState object, and updates only the place property on the copied object.

## Side Effects:

A side effect is something that makes a function impure. Functions can be classified as pure and impure, simply put pure functions don't have side effects.

A **pure** function should receive specific input. That is a specific parameter will always return the exact same output. No matter how many times it gets invoked.

An **impure** function will perform a side effect. That means it will do things such as invoke console log, invoke, fetch or invoke browsers geolocation functionality.

The question then comes, how do we deal with impure functions? We can do this by using the `useEffect` hook. Consider the following code:
```jsx
import {useEffect} from 'react';

function ShoppingCart(props){
  const total = props.count * porps.price;

  useEffect(function() {
    console.log(total);
  }, [])

  return <h1>Total: {total}</h1>
}
```

First, we need to import the `useEffect` hook from react the `useEffect` hook works by accepting two parameters. The first is a callback function. The second parameter is an array. This array can be kept empty which is perfectly valid while the syntax is valid. 

We can simplify the `useEffect` block of code as follows:
```jsx
useEffect(() => console.log(total), []);
```

The code you place inside the `useEffect` hook always runs after your component mounts or, in other words, after React has updated the DOM. By default, if no second argument is provided to the `useEffect` function, the effect will run after every render. However, that may cause performance issues.

In the below example, the integer variable version is passed as the second parameter. That means that the effect will only be re-run if the version number changes between renders:
```jsx
useEffect(() => { 
  document.title = `Little Lemon, v${version}`;
}, [version]); // Only re-run the effect if version changes 
```

Some side effects may need to clean up resources or memory that is not required anymore, avoiding any memory leaks that could slow down your applications.

For example, you may want to set up a subscription to an external data source. In that scenario, it is vital to perform a cleanup after the effect finishes its execution.

How can you achieve that? In line with the previous point of splitting the code based on what it is doing, the useEffect hook has been designed to keep the code for adding and removing a subscription together, since it’s tightly related. 

If your effect returns a function, React will run it when it’s time to clean up resources and free unused memory.

```jsx
function LittleLemonChat(props) { 
  const [status, chatStatus] = useState('offline'); 

  useEffect(() => { 
    LemonChat.subscribeToMessages(props.chatId, () => setStatus('online')) 

    return () => { 
      setStatus('offline'); 
      LemonChat.unsubscribeFromMessages(props.chatId); 
    }; 
  }, []); 

  // ... 
} 
```

## The Rules Of Hooks:

There are a few basic rules to hooks that you need to be aware of and follow in your React apps. The four main rules of hooks are as follows.

1. You should only call hooks from a React component function.
2. You should only call hooks at the top level of a React component function.
3. You are allowed to call multiple state hooks or effect hooks inside a component.
4. Always make these multiple hook calls in the same sequence.

## Fetching Data:

The `Fetch` function is a very useful tool, but there are some important things that you need to understand before you start using them.

Fetch is used to make a server requests to retrieve some JSON data from it. Fetch API is a set of functionalities that we have at our disposal to use in JavaScript to make such a server request. The problem with this approach is that the next step cannot start before the previous one is finished. That's what's known as single-threaded execution. Since JavaScript is not at all equipped to multitask, a way to go around this issue is as follows:

1. Gets details
2. Sends for processing
> a - Clerk weighs package
> b - Pastes stamp
> c - Charges service fees
> d - Package back to office
3. Next customer
4. Receives completed results as per point 2
5. Repeats for next customer

Essentially, this delegation of duties is what's referred to as asynchronous JavaScript. The fetch function is what's known as a façade function. Meaning it's a function that looks like it's part of JavaScript, but actually it is just a way for me to call a browser API from JavaScript. 

Being a side-effect, you need to use the useEffect hook to deal with using the Fetch API calls in React.

To understand what that entails, let us explore it with a code example where a component is fetching some data from an external API to display information about a cryptocurrency.
```jsx
import { useState, useEffect } from "react"; 
 
export default function App() { 
  const [btcData, setBtcData] = useState({}); 
  useEffect(() => { 
    fetch(`https://api.coindesk.com/v1/bpi/currentprice.json`) 
      .then((response) => response.json()) 
      .then((jsonData) => setBtcData(jsonData.bpi.USD)) 
      .catch((error) => console.log(error)); 
  }, []); 
 
  return ( 
    <> 
      <h1>Current BTC/USD data</h1> 
      <p>Code: {btcData.code}</p> 
      <p>Symbol: {btcData.symbol}</p> 
      <p>Rate: {btcData.rate}</p> 
      <p>Description: {btcData.description}</p> 
      <p>Rate Float: {btcData.rate_float}</p> 
    </> 
  ); 
} 
```

This example shows that in order to fetch data from a third party API, you need to pass an anonymous function as a call to the useEffect hook. The code above emphasizes the fact that the `useEffect` hook takes two arguments, and that the first argument holds the anonymous function, which, inside its body, holds the data fetching code.

Very often, the response from fetching third-party data might fail, or be delayed. That's why it can be useful to provide different renders, based on whether or not the data has been received.
```jsx
 return someStateVariable.length > 0 ? ( 
    <div> 
      <h1>Data returned:</h1> 
      <h2>{someStateVariable.results[0].price}</h2> 
    </div> 
  ) : ( 
    <h1>Data pending...</h1> 
  ); 
```

# Advanced Hooks: