# Lists:

Maybe you've used an app to order food, scrolling through different menus hoping to find what you'd like. Well, lists like this are common to almost every app, which is why it's important that we know how to manipulate them in JavaScript.

## Rendering Lists:
When we need to render lists we need to fetch the data from somewhere. However, when fetching data from a third party like this, you are generally provided with more data than you need. This means that you may need to write more code to handle the data in order to retrieve just the information you need. hat's where the `map()` method comes in as a way to ignore everything that you do not want displayed on screen and extract only the data that your users care about.

```jsx
const data = []; //Imagine we have an array with data containing id, title, description, image and price.

const topDesserts = data.map(dessert => {
  return (
    content: `${dessert.title} - ${dessert.description}`,
    price: dessert.price,
  );
})

export default function App(){
  console.log(topDesserts );
}
```

Now, let's explore how to render a list of elements with React. We will use a list of desserts again, each one having the following properties, `ID`, `title`, `image`, `description`, and `price`.

```jsx
const data = []; //Imagine we have an array with data containing id, title, description, image and price.

function App(){
  const listItems = data.map(dessert => {
    const itemText = `${dessert.title} - ${dessert.description}`;
    return (
      <li>{itemText}</li>
    );
  });

  return(
    <div>
      <ul>
        {listItems}
      </ul>
    </div>
  );
}

export default App;
```

## Keys:

Because React is fast by default and designed with out-of-the-box performance in mind, you usually don't have to think about updates in your UIs. When computing a change, React applies it's stiffening algorithm to calculate the minimum number of changes that are necessary to perform an update in your tree of components. Although this algorithm works perfectly most of the time, as mentioned earlier, there are some cases where React can't make important assumptions to find the most optimal path for an update, which means the developer will need to step in.

![Screenshot 2023-01-08 163038](https://user-images.githubusercontent.com/67701001/211201874-b82f7e6c-39c6-43ba-964a-a22c5b84dbdf.png)

Keys are identifier's that help React to determine which items have changed or added or are removed. They also instruct how to treat a specific element when an update occurs and whether its internal state should be preserved or not. The general rule of thumb with keys is to use a stable identifier that is unique among its siblings. This allows React to reuse as many elements from the list as possible, avoiding unnecessary recreations, especially when their content is exactly the same and the only thing that has changed is their position in the list.

# Forms:

From simple email inputs and subscribing to newsletters, to more complex forms such as creating an account on your favorite social media platform , forms are everywhere.

## Controlled Components:

Controlled components are a set of components that offer a declarative application programming interface or API to enable full control of the state of form elements at any point in time using React state. Rather than relying on the native state from DOM elements, the React state is made the single source of truth, controlling the displayed value of your form elements at all times.

The way you perform this state delegation is via the value prop. Value is a special property, the React added to most of the form elements to determine the input content at any point in time during the render life cycle. 

The `onChange` callback receives an event parameter, which is an event object representing the action that just took place similar to events on DOM elements.

Controlled inputs accept their current value as a prop and a callback to change that value. That implies that the value of the input has to live in the React state somewhere. Typically, the component that renders the input (like a form component) saves that in its state:
```jsx
const Form = () => { 
 const [value, setValue] = useState(""); 

 const handleChange = (e) => { 
   setValue(e.target.value) 
 } 

 return ( 
   <form> 
     <input 
       value={value} 
       onChange={handleChange} 
       type="text" 
     /> 
   </form> 
 ); 
}; 
```

here are some specific form inputs that are always uncontrolled, like the file input tag. 

In React, an `<input type="file" />` is always an uncontrolled component because its value is read-only and can't be set programmatically. 
```jsx
const Form = () => { 
 const fileInput = useRef(null); 

 const handleSubmit = (e) => { 
   e.preventDefault(); 
   const files = fileInput.current.files; 
   // Do something with the files here 
 } 

 return ( 
   <form onSubmit={handleSubmit}> 
     <input 
       ref={fileInput} 
       type="file" 
     /> 
   </form> 
 ); 
}
```

# React Context:

If we want to understand props and state in react, imagine you have multiple buildings for a restaurant franchise. The blueprints for the new locations are react components, whereas the specific configurations for each location are what react props and state represent.

## Props & State:
Props and state are both plain JavaScript or JS objects that React uses to hold information. **Props** get passed to the component like parameters in a function where as **state** is managed within the component like variables declared within a function. Both props and state _trigger_ a render update.

How do we know when to use state and when to use props? The rule of thumb is that if a component needs to alter one of its attributes at some point in time, that attributes should be part of its state. Otherwise it should just be a prop for that component. 

Components can be stateless or stateful. _Stateless_ components have only props and no state, _stateful_ components have both props and state.

![Screenshot 2023-01-12 140007](https://user-images.githubusercontent.com/67701001/212061224-d7c9d81e-71dd-44a5-abd6-bf3668b08324.png)

## Context:

A big problem we face as developers is _prop drilling_. Prop Drilling is when you have to pass information down the tree to child components even though some of them won't need that data. The way React has solved this problem is by introducing the context application programming interface or **API**. Context provides an alternative way to pass data through the component tree without having to pass props down manually at every level. It is the right tool when you need to share data that can be considered global for a tree of React components.
