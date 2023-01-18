# JSX Deep Dive:

JSX is a syntax extension to JavaScript that React uses to describe what the UI should look like. However, even though JSX looks like HTML, it's essentially a more powerful abstraction that combines both markup and business logic into an entity called a component. 

## JSX, Components and Elements:

We know that our UI is comprised of a bunch of components in our DOM. The final web pages that React produces are nothing more than pure HTML, CSS, and JavaScript.

![Screenshot 2023-01-17 114233](https://user-images.githubusercontent.com/67701001/212863964-6c216c1b-40e6-459a-a9b1-1f197abab154.png)

When react analyzes your rendering methods from all your components, it takes the whole JSX tree, starting from the root and creates an intermediary representation. This representation is essentially another tree similar to before, but where each node instead of being JSX is a plain object describing a component instance or DOM node and its desired properties. This plane object is what React defines as an element.

![Screenshot 2023-01-17 114233](https://user-images.githubusercontent.com/67701001/212864772-7145cc6a-cee5-48a3-9d9d-58a8c955d93f.png)

Once React finishes the process of identifying all user defined components from the tree of elements, it will convert them into DOM elements. The result is what is generally known as the virtual DOM. A JavaScript alternative representation of the real DOM.

What are the steps involved when there is a new change in your UI? 
1. React will take all your JSX and produce a new UI representation as a tree of elements. 
2. It will compare it with the previous representation that is kept in memory. 
3. It will calculate the difference in a tree, recall that since each node in the tree is a JavaScript object, this diffing operation is very fast. 
4. Based on that difference, it will apply the minimum number of changes to the underlying DOM nodes in order to process the update.

![Screenshot 2023-01-17 115135](https://user-images.githubusercontent.com/67701001/212865999-29ca38f3-6edf-46bb-affa-21f6cc144416.png)


## Component composition with children:

When designing React components, one of the most important properties developers tend to overlook is the children prop. The children prop which is a special property all components have, is the foundation for the React powerful composition model.

There are two main features that enable component composition; containment and specialization.

### Containment:

Containment refers to the fact that some components don't know their children ahead of time. This is especially common for components like a sidebar or a dialog, where they delimit a specific area in your UI to contain other elements.

### Specialization:

Specialization defines components as being special cases of other components.

## Children:

In JSX expressions, the content between an opening and closing tag is passed as a unique prop called children. There are several ways to pass children, such as rendering string literals or using JSX elements and JavaScript expressions. It is also essential to understand the types of JavaScript values that are ignored as children and don’t render anything.

A React component can also return a bunch of elements without wrapping them in an extra tag. For that, you can use React Fragments either using the explicit component imported from React or empty tags, which is a shorter syntax for a fragment. 
```jsx
return (
  <React.Fragment>
    <li>Pizza margarita</li>
    <li>Pizza diavola</li>
  </React.Fragment>
);

return (
  <>
    <li>Pizza margarita</li>
    <li>Pizza diavola</li>
  </>
);
```

You can pass any JavaScript expression as children by enclosing it within curly braces, {}. The below expressions are identical:
```jsx
function Dessert(props) {
  return <li>{props.title}</li>;
}

function List() {
  const desserts = ['tiramisu', 'ice cream', 'cake'];
  return (
    <ul>
      {desserts.map((dessert) => <Item key={dessert} title={dessert} />)}
    </ul>
  );
}
```

## Manipulating Children:

React children is one of the special props all your components have implicitly that along with the react composition model, enables a new paradigm of component design. We can go even further and transform our children's elements in any way, shape, or form.

Imagine we have an app that racks the incoming orders of customers to a restaurant. We want to display these incoming orders in a specific way. We can do this by using two of Reacts API's, `React.cloneElement` and `React.children`. 

### React.cloneElement:

This is part of the react top-level API and it's used to manipulate and transform elements. Top-level API refers to the way you would import those functions from the react package.

`React.cloneElement(element, [props])` effectively clones and returns a new copy of a provided element. The first argument is the react element you would like to clone, and the second argument is the prompts that will be added and merged with the original props passed into the component. 

This API is useful to allow a parent to perform the following operations;
- modify children properties
- add to children properties 
- extend the functionality of children components

```jsx
const buttonElement = {
  type: SubmitButton,
  props: {
    color: "green",
    children: "Submit!"
  },
};

const output = React.cloneElement(buttonElement, {disabled: false});
```

### React.children:

This provides utilities for dealing with the `props.children` data structure. The most important method is the map function. `React.children.map` is very similar to the map function from arrays and invokes a function in every child contained within its children prop, performing a transformation and returning a new element.

```jsx
import './App.css';

const Row = ({children}) => {

  const childStyle = {
    marginLeft: `${spacing}px`,
  };

  return (
    <div className='Row'>
      {React.Children.map(children, (child, index) => {
        return React.cloneElement(child, {
          style: {
            ...child.props.style,
            ...(index > 0 ? childStyle : {})
          }
        });
      })}
    </div>
  );
};

function App() {
  return (
    <div className='App' >
      <Row spacing={32}>
        <p>Pizza Maaragarita</p>
        <p>2</p>
        <p>305</p>
        <p>10:30</p>
        <p>John</p>
      </Row>
    </div>
  );
}

export default App;
``` 

## Spread Operator:
The spread operator(`...`) is one of the coolest additions to the JavaScript language. Thanks to the spread operator, which is represented by three dots. Common operations that previously required a bit more code like cloning an object or array are now so much simpler. 

Let's imagine we want to build a button component and then reuse it wherever we need. However, a button presents dozens of different properties for customization. Instead of having to specify each of them manually, the spread operator can be used to forward all of them without typing each one manually. React embraces this operator at its core when it comes to props. 

The spread operator can be applied to different data types in JavaScript such as arrays, objects and even strings.

Copying and merging objects are the two main operations you may perform with these operators. For a simple copy of an object, this is the syntax required:
```js
const order = {
  id: 1,
  username: "John Doe",
  item: "pizza",
  prince: "30.00"
}

const orderCopy = {...order};

const orderAmend = {
  ...order,
  item: "Burger",
};
```

In React we can do the following:
```jsx
function OrderList(){
  const order = {
    id: 1,
    username = "John Doe",
    item: "Pizza",
    price: "30.00"
  };

  return <Order {...order} />
}
```

# Reusing Behavior:

When building React applications, you will find yourself creating some generic functionality that is not related to the applications business logic and that is needed in many places. For example, think about managing different permission roles, handling errors, or even logging. They are all required for any application, but are not necessary from the business point of view. This group of functionality is what falls into the category of cross-cutting concerns.

## Cross-cutting Concerns:

A higher-order component also known as a HOC is an advanced pattern that emerges from React's compositional nature. Specifically, a higher-order component is a function that takes a component and returns a new component. Whereas a component transforms props into UI, a higher-order components transforms a component into another component. 
```jsx
const EnhancedComponent = higherOrderComponent(WrappedComponent);
```

HOC adds features to a component. In other words, it enhances it. That's why they shouldn't drastically alter their original contract. Instead, the component returned from a HOC is expected to have a similar interface to the wrapped component.

HOCs should spread and pass through all the props that are unrelated to their specific concern, helping ensure that HOCs are as flexible and reusable as possible, as demonstrated in the example below:
```jsx
const withMousePosition = (WrappedComponent) => {
  const injectedProp = {mousePosition: {x: 10, y: 10}};

  return (originalProps) => {
    return <WrappedComponent injectedProp={injectedProp} {...originalProps} />;
  };
};
```

The most common signature for HOCs uses a functional programming pattern called "currying" to maximize function composition. This signature is used extensively in React libraries, such as [React Redux](https://react-redux.js.org/api/connect), which is a popular library for managing state in React applications.
```jsx
const EnhancedComponent = connect(selector, actions)(WrappedComponent);
```

## Render Props:

There are several tools you can use to share code between react components. We are going to look at the render props pattern.

The render props technique is so appropriately named that it's almost self explanatory. It's about using a prop called render with a particular attribute that it has to be a function. To be more precise, a component with a render prop takes a function that returns a react element and calls that function inside its render logic.

# React Testing Library:

How could we guarantee that the app we created works as intended? Well, we may choose to rely on our methodical ability to manually interact with all the different parts of the application, ensuring the app is fully functional. However, manually testing every new incremental change we'd like to make is likely to be tedious, error-prone, and time-consuming, especially as your app grows in complexity.

## Testing:

What are the best practices we need to keep in mind when writing your tests? 

1. Our tests need to avoid including implementation details of our components.
2. The more our test resemble the way our software is used, the more confidence they can give us.
3. We also want out tests to be maintainable in the long run.

React uses two tools to endorse our tests, Jest and the React testing library.

Jest is a JavaScript test runner that lets you access an artificial DOM called JSDOM. While JSDOM is only an approximation of how the browser works, it is often good enough for testing React components. Jest provides a good iteration speed combined with powerful features like mocking modules, so you can have more control over how the code executes. 

The second tool is React Testing Library, which is a set of utilities that let you test React components without relying on their implementation details. React Testing Library has been designed to fulfill all the best practices highlighted before, so that you get a well-configured testing environment out of the box, and are able to focus on the business logic your tests need to run assertions on.

When you start a new project with Create React app, you already get both Jest and React testing library pre-installed by default. Plus both tools are already pre-configured, and there's an example test file in your root folder called `app.test.js`.

```jsx
import {render, screen} from '@testing-library/react';
import App from './App';

test("renders a link that points to a url", () => {
  render(<App />);
  const linkElement = screen.getByText("Our Restaurant");
  expect(linkElement),toBeInTheDocument();
});
```

The first thing we need to do is to import both render and screen from the React Testing Library. The render function is used to render the component we would like to test and perform assertions against.

React Testing Library also exports a screen object, which is a reference to that object, and has every query prebound to it, meaning that it will automatically ask the whole document when running a search. 

Jest provides the global `test()` function, which takes a text description as the first argument, and a function to compose all the steps your test needs to go through as a second argument. This function does not need to be imported since Jest injects it automatically in all your test files.

The first step is to render the app component in the artificial DOM environment. Secondly, I used the screen object to create a query against the `document.body`. In this case, I am using the `getByText` utility to ask the body tag of the document if it can find an element inside with a string called Little Lemon Restaurant, and store the result of that finding in the link element object. If the search is successful, `getByText` will return the found element. Otherwise, it will return null. Finally, to complete the test, I perform an assertion asking whether the link element from the query above is present in the document, meaning whether it's currently visible on the screen. For that, the global expect function is used.
