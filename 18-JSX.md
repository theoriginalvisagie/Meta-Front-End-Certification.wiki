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