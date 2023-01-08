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