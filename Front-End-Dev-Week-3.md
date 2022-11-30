## Intro To UI Frameworks and Libraries:

Just as you can either cook a meal on your own, or by using a recipe, so can we as developers either build a website from scratch or by using frameworks and libraries.

## Working With Libraries:

We know that we write code in our application and then in turn it communicates with API's provided by libraries and frameworks. 

![Screenshot 2022-11-27 181721](https://user-images.githubusercontent.com/67701001/204145776-7ba2688b-db07-4a01-becb-da1846fd750e.png)

We will need to include the libraries and frameworks with the application if we are going to deploy it to a live server.

These are called _dependencies_, because our application depends on it.

A library we can use is called **Bootstrap**. You can navigate to the [docs](https://getbootstrap.com/docs/5.2/getting-started/introduction/) to read up on it.

We need to include the library in our ```<head>``` tags just as we would a normal CSS file.
```html
<head>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
</head>
```

We need to add the JavaScript Library as well. We add a ```script``` link to the ```<body>``` part of our HTML file.
```html
<body>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>
</body>
```

A full boiler plate example will look as follows:
```html
<!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
            <title>Document</title>
        </head>
        <body>
            <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>
        </body>
    </html>
```

What happens if we have multiple dependencies that have dependencies within themselves? Or how do we know we are using the same versions as the rest of the team.

This is where we use _Package Managers_. This is a tool that automatically downloads and install dependencies/packages.

![Pack Man](https://user-images.githubusercontent.com/67701001/204146361-f2010814-0314-47ca-a9db-24e9b5e417ef.png)


Now that we have all of our packages, we need to include them in our project. This can take forever. We have what is called a Bundler. Bundlers create bundles of your packages and install and includes them for you, this gets inserted into a single file to make it easier to handle.


![bundler](https://user-images.githubusercontent.com/67701001/204146524-a3567b5d-85ac-449a-93b8-69c6d8ce9a8c.png)

## Responsive Design:

Responsive design is when a web page can automatically adjust to the screen size of the device it is being viewed on.

![Screenshot 2022-11-30 190231](https://user-images.githubusercontent.com/67701001/204861321-8ba35346-812c-44e6-8b1f-5fbd83ea1bd4.png)

Responsive design is a set of 3 practices:
 - Flexible Grids: Defined in percentages.
 - Fluid Images: Setting the max sizes of an image.
 - Media Queries: CSS queries.

Modern web development is all about **components**. Small pieces of reusable code that allow you to build websites quickly.

## Bootstrap:

Bootstrap is often described as a way to "build fast, responsive sites" and it is a "feature-packed, powerful, and extensible frontend toolkit". 

Some people refer to it as a "front-end" framework, and some are trying to be more specific by referring to it as a "CSS framework" or a “CSS library”.

Simply put, Bootstrap is a library of CSS and JavaScript code that you can combine to quickly build visually appealing websites.

To read more about Bootstrap go [here](https://getbootstrap.com/docs/5.2/getting-started/introduction/). 

## Other CSS Frameworks/Libraries:
As a developer, you'll use many CSS libraries and frameworks throughout your career. As you move on to different projects and as technologies advance, knowing what solutions are available is critical. 

 - [Foundation](https://get.foundation/)
 - [Pure.css](https://purecss.io/)
 - [Tailwind CSS](https://tailwindcss.com/)
 - [UIKit](https://getuikit.com/)
 - [MVP.css](https://andybrewer.github.io/mvp/)

# Introduction To React:

Static content are files that the server transfers just as they are stored. Dynamic content is generated as the _http_ request is made. The webserver communicates with an application server.

## Static Content:
When you want to watch a video, you click on the play button and a request is sent to the server. The server responds by sending back the video and playing it.

## Dynamic Content:
Dynamic content is generated as you use the website. When you login to a website, the server checks that you have an account. After the server responds it sends back the content related to your profile. In general a dynamic website is slower than a static website. To get past this the site uses Caching.

## Single Page Applications:

SPA's have one HTML page that get's sent from the server to the browser. This page's content gets update as the users interact. It allows the user to interact with the site without having to download entire files.

SPA's have two methods of serving content, bundling and lazy loading.

Bundling: The server returns all needed HTML, JS and CSS files immediately.

Lazy Loading: The server only returns the minimum HTML, JS and CSS. 

## What is React:

React is a component based library. React is used to develop SPA's and mobile apps with React Native. Its usefulness comes in by allowing us as developers to write less code and maintain functionality. This helps with maintainability and testing.

The key concepts is its components. A component is a small piece of code such as a music player or a gallery. The beauty of this is, we can reuse the components throughout our project.

## How Does React Work:

Updating the DOM takes time and resources to do it. React components have a 1-to-1 relationship with HTML elements. React has a virtual DOM. It builds this out in memory. 

![Screenshot 2022-11-30 210043](https://user-images.githubusercontent.com/67701001/204885471-fb66bb53-486c-41b9-b1e9-a1e42cd55f01.png)

React uses the virtual DOM to update the browser DOM only when it needs to. It checks to see if the browser DOM matches the Virtual DOM, if nothing has changed then nothing happens, otherwise the one updates the other. This is called _reconciliation_. 

React updates the virtual DOM and compares it to the previous version of the virtual DOM. If a change has occurred, only that element is updated in the browser DOM. Changes on the browser DOM cause the displayed webpage to change.

The Fiber Architecture allows React to incrementally render the web page. What this means is that instead of immediately updating the browser DOM with all virtual DOM changes, React can spread the update over time. But what does "over time" mean?

Imagine a really long web page in the web browser. If the user scrolls to the bottom, the top of the web page is no longer visible. The user then clicks a button on the bottom of the web page that updates some text on the top of the web page.

But the top of the page isn’t visible. Therefore, why update it immediately?

Perhaps there is text currently displayed on the bottom of the page that also updates when the button is clicked. Wouldn’t that be a higher priority to update than the non-visible text?