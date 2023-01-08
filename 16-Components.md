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
