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

