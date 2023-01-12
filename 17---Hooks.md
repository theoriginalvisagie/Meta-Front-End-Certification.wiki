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