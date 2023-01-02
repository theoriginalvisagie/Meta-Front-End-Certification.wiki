# Linking & Routing:

Like the development of rules of airplane construction, after the experimental years of the early web, the Web Design and Development Community settled on a few accepted unexpected designs. The focus and modern website navigation user interfaces is on utility. It's our duty as web developers and designers to follow the best practices that have already been established.

## Navigation:
The most common navigation components are, a horizontal navigation bar, a vertical navigation menu, a menu hiding behind a button, and a footer navigation menu.

![Screenshot 2022-12-30 092022](https://user-images.githubusercontent.com/67701001/210044822-747e1820-30e4-41e1-a677-8c9cceb7c869.png)


If you compare the navigation of websites built with React against HTML and CSS, you will likely find no visual difference. While visually everything looks the same, in the code, React navigation works a bit differently. This is because the entire app is loaded inside a single div. You're not actually visiting different pages like you would with hyperlinks and HTML files. Instead, the content of that single div is controlled by React, and it's based on changes to the virtual DOM. It either updates the existing view or loads a completely new view, giving the user the impression of visiting a completely different URL.

If however, you're in a React elevator, It says if the elevator never moves. Instead, when you press a button in this React's elevator, the entire construction of that given flaw is injected into a single floor of this impossible building. However, this functionality is not available to developers from the React's library itself.

![Screenshot 2022-12-30 092022](https://user-images.githubusercontent.com/67701001/210045039-a63c9e2f-8da6-48b4-8175-60a992ef9e99.png)

In order to achieve this illusion of a multi-page website, we need to add the React router library to our React projects.

We add it by importing the library in `index.js`
```jsx
import {BrowserRouter} from 'react-router-dom';
```

## Conditional Rendering:

State is all the data your app is currently working with. With this in mind, you can decide to conditionally render specific components in your app, based on whether specific state data has specific values. To make this possible, React works with the readily available JavaScript syntax and concepts.

Consider a minimalistic productivity app.

The app takes the client computer’s current datetime, and based on the data, displays one of two messages on the screen:

For workdays, the message is: “Get it done” 

For weekends, the message is: “Get some rest” 

There are a few ways you can achieve this in React.

Example 1:
```jsx
function CurrentMessage() {
    const day = new Date().getDay();
    if (day >= 1 && day <= 5) {
        return <Workdays />
    }
    return <Weekends />
}
```

Example 2:
```jsx
function CurrentMessage(props) {
    if (props.day >= 1 && props.day <= 5) {
        return <Workdays />
    }
    return <Weekends />
}
```

To further improve your CurrentMessage component, you might want to use element variables. This is useful in some cases, where you want to streamline your render code - that is, when you want to separate the conditional logic from the code to render your UI.

Here’s an example of doing this with the CurrentMessage component:
```jsx
function CurrentMessage({day}) {
    const weekday = (day >= 1 && day <= 5);
    const weekend = (day >= 6 && day <= 7);
    let message;

    if (weekday) {
        message = <Workdays />
    } else if (weekend) {
        message = <Weekends />
    } else {
        message = <ErrorComponent />
    }

    return (
        <div>
            {message}
        </div>
    )
}
```

# Using Assets In React:
Users expect things like images, video, or audio for a more complete experience. Fortunately, you're here to learn about assets and how to use them to liven up your app. In React, assets can be things like images, style sheets, fonts, media files, or basically any file that's needed by your app at runtime. In other words, assets are all the files that your React app needs to have access to in order to work as intended.

## Adding Assets:
A common way to do this is to add an assets folder inside of a source folder and keep all your apps assets there.

If we where to render an image of a cat, we would place the image in the `assets` folder and then write a function to return said image:
```jsx
import cat from './assets/images/cat.jpg';

function showAnimal(){
  return(
    <div>
      <image src={cat} alt="picture of cat" />
   </div>
  );
}

export default showAnimal
```

## Bundling:
Bundling is a process that takes all the imported files in an app and joins them into a single file, referred to as a _bundle_. Several tools can perform this bundling. Since, in this course, you have used the `create-react-app` to build various React apps, you will focus on webpack. This is because webpack is the built-in tool for the `create-react-app`.