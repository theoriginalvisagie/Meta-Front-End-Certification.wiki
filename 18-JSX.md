# JSX Deep Dive:

JSX is a syntax extension to JavaScript that React uses to describe what the UI should look like. However, even though JSX looks like HTML, it's essentially a more powerful abstraction that combines both markup and business logic into an entity called a component. 

## JSX, Components and Elements:

We know that our UI is comprised of a bunch of components in our DOM. The final web pages that React produces are nothing more than pure HTML, CSS, and JavaScript.

![Screenshot 2023-01-17 114233](https://user-images.githubusercontent.com/67701001/212863964-6c216c1b-40e6-459a-a9b1-1f197abab154.png)

When react analyzes your rendering methods from all your components, it takes the whole JSX tree, starting from the root and creates an intermediary representation. This representation is essentially another tree similar to before, but where each node instead of being JSX is a plain object describing a component instance or DOM node and its desired properties. This plane object is what React defines as an element.

![Screenshot 2023-01-17 114233](https://user-images.githubusercontent.com/67701001/212864772-7145cc6a-cee5-48a3-9d9d-58a8c955d93f.png)
